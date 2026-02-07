<template>
  <div class="anti-drone-monitor">
    <div class="header">
      <h2>反黑飞无人机监测追踪系统</h2>
      <button @click="toggleMonitor" class="monitor-btn">
        {{ isMonitoring? '暂停实时监测' : '恢复实时监测' }}
      </button>
      <div class="status-tag" :class="hasDrone? 'warning' :'safe'">
        {{ hasDrone? '空域异常（发现无人机）' : '空域安全' }}
      </div>
      <button @click="toggleDroneInfo" class="info-toggle-btn">
        {{ isDroneInfoVisible? '关闭无人机信息' : '打开无人机信息' }}
      </button>
    </div>
    <div class="map-container" ref="mapContainer"></div>
    <div class="drone-info-box" v-if="hasDrone && isDroneInfoVisible">
      <span class="close-btn" @click="toggleDroneInfo">×</span>
      <div class="drone-info-item"
           v-for="(drone, idx) in droneList"
           :key="idx"
           @click="flyToDrone(drone)"
           :class="drone.isUnknown? 'unknown-item' : 'known-item'">
        <span class="tag" v-if="drone.isUnknown">未知</span>
        <span class="tag" v-else>已知</span>
        <span>ID: {{ drone.id }} - 坐标: {{ drone.lat.toFixed(4) }}, {{ drone.lng.toFixed(4) }}</span>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import L from 'leaflet';
import 'leaflet/dist/leaflet.css';

const mapContainer = ref(null);
const map = ref(null);
const hasDrone = ref(false);
const droneList = ref([]);
const isDroneInfoVisible = ref(false);
const isMonitoring = ref(true);
let monitorTimer = null;

const baseDroneIcon = L.icon({
  iconUrl: 'https://img.icons8.com/fluency/64/000000/drone.png',
  iconSize: [40, 40],
  iconAnchor: [20, 20]
});

onMounted(() => {
  map.value = L.map(mapContainer.value).setView([39.9042, 116.4074], 13);
  L.tileLayer('https://webst02.is.autonavi.com/appmaptile?style=6&x={x}&y={y}&z={z}', {
    attribution: '© 高德地图'
  }).addTo(map.value);

  startRealTimeMonitor();
});

onUnmounted(() => {
  clearInterval(monitorTimer);
});

const startRealTimeMonitor = () => {
  monitorTimer = setInterval(() => {
    if (isMonitoring.value) {
      scanAirspace();
    }
  }, 60000);
};

const scanAirspace = () => {
  droneList.value.forEach(d => {
    d.marker?.remove();
    d.circle?.remove();
  });
  droneList.value = [];

  const isDetected = Math.random() > 0.4;
  hasDrone.value = isDetected;

  if (isDetected) {
    // 修改这里，使生成的无人机数量在3到8之间
    const count = Math.floor(Math.random() * 6) + 3;
    const center = map.value.getCenter();
    for (let i = 0; i < count; i++) {
      const lat = center.lat + (Math.random() - 0.5) * 0.05;
      const lng = center.lng + (Math.random() - 0.5) * 0.05;
      const isUnknown = Math.random() > 0.5;

      const marker = L.marker([lat, lng], {
        icon: baseDroneIcon,
        className: isUnknown? 'unknown-marker' : 'known-marker'
      }).addTo(map.value);

      const popupContent = isUnknown
      ? `<div class="unknown-popup"><b>未知无人机</b><br>ID：未知<br>坐标：${lat.toFixed(4)}, ${lng.toFixed(4)}</div>`
        : `<div class="known-popup"><b>已知无人机</b><br>ID：DR-${Date.now() + i}<br>坐标：${lat.toFixed(4)}, ${lng.toFixed(4)}</div>`;
      marker.bindPopup(popupContent);

      let circle = null;
      if (isUnknown) {
        circle = L.circle([lat, lng], {
          radius: 500,
          color: 'red',
          fillColor: '#ff0000',
          fillOpacity: 0.1
        }).addTo(map.value);
      }

      droneList.value.push({
        id: isUnknown? '未知' : `DR-${Date.now() + i}`,
        lat,
        lng,
        isUnknown,
        marker,
        circle
      });
    }
  }
};

const toggleMonitor = () => {
  isMonitoring.value =!isMonitoring.value;
};

const toggleDroneInfo = () => {
  isDroneInfoVisible.value =!isDroneInfoVisible.value;
};

const flyToDrone = (drone) => {
  map.value.flyTo([drone.lat, drone.lng], 15);
};
</script>

<style scoped>
.anti-drone-monitor {
  width: 100vw;
  height: 100vh;
  display: flex;
  flex-direction: column;
  background: #f5f7fa;
  margin: 0;
  padding: 0;
}
.header {
  padding: 15px 20px;
  background: #1a1a2e;
  color: white;
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.monitor-btn {
  padding: 8px 20px;
  background: #ff9500;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}
.status-tag {
  padding: 4px 12px;
  border-radius: 20px;
  font-size: 14px;
}
.status-tag.safe {
  background: #4cd964;
  color: white;
}
.status-tag.warning {
  background: #ff3b30;
  color: white;
}
.map-container {
  flex: 1;
  width: 100%;
  height: calc(100vh - 80px);
  min-height: 500px;
  position: relative;
  z-index: 0;
}
.unknown-marker img {
  border: 3px solid red;
  border-radius: 50%;
  animation: blink 1.5s infinite alternate;
}
.known-marker img {
  border: 3px solid #0088ff;
  border-radius: 50%;
}
@keyframes blink {
  0% { opacity: 0.6; }
  100% { opacity: 1; }
}
.unknown-popup b {
  color: red;
}
.known-popup b {
  color: #0088ff;
}
.drone-info-box {
  position: absolute;
  top: 80px;
  right: 20px;
  background: rgba(255, 255, 255, 0.8);
  border-radius: 8px;
  padding: 10px;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.2);
  z-index: 100;
}
.close-btn {
  position: absolute;
  top: 10px;
  right: 10px;
  cursor: pointer;
  font-size: 16px;
}
.drone-info-item {
  padding: 5px 10px;
  margin: 5px 0;
  border-radius: 4px;
  cursor: pointer;
  display: flex;
  align-items: center;
  gap: 8px;
}
.unknown-item {
  background: rgba(255, 0, 0, 0.1);
}
.known-item {
  background: rgba(0, 136, 255, 0.1);
}
.tag {
  padding: 2px 6px;
  border-radius: 4px;
  font-size: 12px;
  font-weight: bold;
}
.unknown-item .tag {
  background: red;
  color: white;
}
.known-item .tag {
  background: #0088ff;
  color: white;
}
.info-toggle-btn {
  padding: 8px 20px;
  background: #777;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}
</style>