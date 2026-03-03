<template>
  <div class="map-container">
    <div id="map" class="map"></div>
    <div class="control-panel">
      <el-button @click="onZoom(true)">放大一级</el-button>
      <el-button @click="onZoom(false)">缩小一级</el-button>
      <el-button @click="onMoveWh">移动到武汉</el-button>
      <el-button @click="onRestore">复位</el-button>
      <el-button @click="() => onScaleChange('line')">比例尺线</el-button>
      <el-button @click="() => onScaleChange('bar')">比例尺条</el-button>
      <button @click="toggleMeasure">{{ isMeasuring ? '停止测距' : '开始测距' }}</button>
      <button @click="toggleAreaMeasure">{{ isMeasuringArea ? '停止测面积' : '开始测面积' }}</button>

      <div class="coord-inputs">
        <input v-model="inputLon" placeholder="经度" type="number" step="0.0001" />
        <input v-model="inputLat" placeholder="纬度" type="number" step="0.0001" />
        <el-button @click="jumpToCoord">跳转</el-button>
      </div>

      <div class="search-panel">
        <input v-model="searchName" placeholder="输入小区名" />
        <el-button @click="jumpToHouse">跳转小区</el-button>
      </div>
    </div>

    <div class="info-panel" v-if="selectedHouse">
      <h3>小区信息</h3>
      <p>小区: {{ selectedHouse.name }}</p>
      <p>房价: {{ selectedHouse.price }} 元/m²</p>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import 'ol/ol.css'
import Map from 'ol/Map'
import View from 'ol/View'
import TileLayer from 'ol/layer/Tile'
import XYZ from 'ol/source/XYZ'
import VectorLayer from 'ol/layer/Vector'
import VectorSource from 'ol/source/Vector'
import { Style, Fill, Stroke, Circle as CircleStyle } from 'ol/style'
import Feature from 'ol/Feature'
import Point from 'ol/geom/Point'
import ScaleLine from 'ol/control/ScaleLine'
import MousePosition from 'ol/control/MousePosition'
import OverviewMap from 'ol/control/OverviewMap'
import Overlay from 'ol/Overlay'
import { Draw } from 'ol/interaction'
import { getLength, getArea } from 'ol/sphere'
import { unByKey } from 'ol/Observable'
import { GeoJSON } from 'ol/format'

let map, view
let zoom, center, rotation
let scaleControl = null
let draw = null
let areaDraw = null
let listener = null
let areaListener = null

const isMeasuring = ref(false)
const isMeasuringArea = ref(false)
const inputLon = ref('')
const inputLat = ref('')
const searchName = ref('')
const selectedHouse = ref(null)

const measureVectorSource = new VectorSource()
const measureVectorLayer = new VectorLayer({
  source: measureVectorSource,
  style: new Style({
    stroke: new Stroke({ color: 'rgba(255, 0, 0, 0.7)', width: 2 }),
    fill: new Fill({ color: 'rgba(0, 0, 255, 0.1)' })
  })
})

const houseLayerSource = new VectorSource()
const houseLayer = new VectorLayer({
  source: houseLayerSource,
  style: new Style({
    image: new CircleStyle({
      radius: 5,
      fill: new Fill({ color: 'orange' }),
      stroke: new Stroke({ color: 'white', width: 1 })
    })
  })
})

const initMap = () => {
  const baseLayer = new TileLayer({
    source: new XYZ({
      url: 'https://webst0{1-4}.is.autonavi.com/appmaptile?style=8&x={x}&y={y}&z={z}'
    })
  })

  view = new View({
    center: [114.31667, 30.51667],
    zoom: 10,
    projection: 'EPSG:4326'
  })

  map = new Map({
    target: 'map',
    layers: [baseLayer, measureVectorLayer, houseLayer],
    view
  })

  zoom = view.getZoom()
  center = view.getCenter()
  rotation = view.getRotation()

  onScaleChange('line')

  const mousePosition = new MousePosition({
    className: 'mousPos',
    projection: 'EPSG:4326',
    coordinateFormat: c => `经度: ${c[0].toFixed(5)}, 纬度: ${c[1].toFixed(5)}`
  })
  map.addControl(mousePosition)

  const overviewMap = new OverviewMap({
    collapsed: false,
    layers: [new TileLayer({ source: baseLayer.getSource() })]
  })
  map.addControl(overviewMap)

  map.on('click', e => {
    map.forEachFeatureAtPixel(e.pixel, feature => {
      const props = feature.getProperties()
      if (props.name) selectedHouse.value = props
    })
  })
}

const loadHouseData = async () => {
  const res = await fetch('/src/house_prices.geojson')
  const geojsonData = await res.json()
  const features = new GeoJSON().readFeatures(geojsonData, { featureProjection: 'EPSG:4326' })
  houseLayerSource.addFeatures(features)
}

const jumpToHouse = () => {
  const features = houseLayerSource.getFeatures()
  const targetFeature = features.find(f => {
    const featureName = f.get('name')?.trim().toLowerCase()
    const inputName = searchName.value.trim().toLowerCase()
    return featureName === inputName
  })

  if (!targetFeature) {
    alert('未找到该小区')
    return
  }

  const coord = targetFeature.getGeometry().getCoordinates()
  view.setCenter(coord)
  view.setZoom(15)
  selectedHouse.value = targetFeature.getProperties()
}

const onZoom = isZoomIn => {
  const curZoom = view.getZoom()
  view.setZoom(isZoomIn ? curZoom + 1 : curZoom - 1)
}
const onMoveWh = () => {
  view.setCenter([114.31667, 30.51667])
  view.setZoom(12)
}
const onRestore = () => {
  view.setZoom(zoom)
  view.setCenter(center)
  view.setRotation(rotation)
}
const onScaleChange = type => {
  if (scaleControl) map.removeControl(scaleControl)
  scaleControl = new ScaleLine({ bar: type === 'bar', units: 'degrees' })
  map.addControl(scaleControl)
}
const toggleMeasure = () => {
  isMeasuring.value = !isMeasuring.value
  if (isMeasuring.value) startMeasure()
  else map.removeInteraction(draw)
}
const toggleAreaMeasure = () => {
  isMeasuringArea.value = !isMeasuringArea.value
  if (isMeasuringArea.value) startMeasureArea()
  else map.removeInteraction(areaDraw)
}
const startMeasure = () => {
  draw = new Draw({ type: 'LineString', source: measureVectorSource })
  let tooltipElement = null
  let tooltip = null
  draw.on('drawstart', evt => {
    tooltipElement = document.createElement('div')
    tooltipElement.className = 'ol-tooltip ol-tooltip-measure'
    tooltip = new Overlay({
      element: tooltipElement,
      offset: [0, -15],
      positioning: 'bottom-center'
    })
    map.addOverlay(tooltip)
    const geometry = evt.feature.getGeometry()
    listener = geometry.on('change', evt => {
      const geom = evt.target
      tooltipElement.innerHTML = formatLength(geom)
      tooltip.setPosition(geom.getLastCoordinate())
    })
  })
  draw.on('drawend', () => {
    tooltipElement.className = 'ol-tooltip ol-tooltip-static'
    tooltip.setOffset([0, -7])
    unByKey(listener)
  })
  map.addInteraction(draw)
}
const startMeasureArea = () => {
  areaDraw = new Draw({ type: 'Polygon', source: measureVectorSource })
  let tooltipElement = null
  let tooltip = null
  areaDraw.on('drawstart', evt => {
    tooltipElement = document.createElement('div')
    tooltipElement.className = 'ol-tooltip ol-tooltip-measure'
    tooltip = new Overlay({
      element: tooltipElement,
      offset: [0, -15],
      positioning: 'bottom-center'
    })
    map.addOverlay(tooltip)
    const geometry = evt.feature.getGeometry()
    areaListener = geometry.on('change', evt => {
      const geom = evt.target
      tooltipElement.innerHTML = formatArea(geom)
      tooltip.setPosition(geom.getInteriorPoint().getCoordinates())
    })
  })
  areaDraw.on('drawend', () => {
    tooltipElement.className = 'ol-tooltip ol-tooltip-static'
    tooltip.setOffset([0, -7])
    unByKey(areaListener)
  })
  map.addInteraction(areaDraw)
}
const formatLength = line => {
  const length = getLength(line, { projection: 'EPSG:4326' })
  return length > 100 ? `${(length / 1000).toFixed(2)} km` : `${length.toFixed(2)} m`
}
const formatArea = polygon => {
  const area = getArea(polygon, { projection: 'EPSG:4326' })
  return area > 1000000 ? `${(area / 1e6).toFixed(2)} km²` : `${area.toFixed(2)} m²`
}
const jumpToCoord = () => {
  const lon = parseFloat(inputLon.value)
  const lat = parseFloat(inputLat.value)
  if (isNaN(lon) || isNaN(lat) || lon < -180 || lon > 180 || lat < -90 || lat > 90) {
    alert('请输入有效的经纬度坐标')
    return
  }
  view.setCenter([lon, lat])
  view.setZoom(13)
}

onMounted(async () => {
  initMap()
  await loadHouseData()
})
</script>

<style>
.map-container { position: relative; width: 100vw; height: 100vh; }
.map { width: 100%; height: 100%; }
.control-panel {
  position: absolute;
  top: 10px;
  left: 80px;
  display: flex;
  flex-direction: column;
  gap: 8px;
  z-index: 1000;
}
.mousPos {
  position: absolute;
  top: 8px;
  right: 8px;
  color: red;
  background: rgba(255, 255, 255, 0.7);
  padding: 4px;
  border-radius: 4px;
}
.coord-inputs, .search-panel {
  display: flex;
  flex-direction: column;
  gap: 4px;
  margin-top: 10px;
}
.coord-inputs input, .search-panel input {
  padding: 4px;
  font-size: 14px;
  width: 160px;
}
.info-panel {
  position: absolute;
  top: 10px;
  right: 10px;
  background: rgba(255,255,255,0.9);
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 4px;
  z-index: 1000;
}
.ol-tooltip {
  color: #000000 !important;
  font-size: 16px !important;
  font-weight: bold !important;
  padding: 4px 8px !important;
  border-radius: 2px !important;
}
.ol-tooltip-measure, .ol-tooltip-static {
  background: rgba(166, 164, 164, 0.8) !important;
}
</style>
