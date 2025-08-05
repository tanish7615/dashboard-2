<template>
  <div class="card h-500 border-100 shadow-sm">
    <div class="card-header bg-white border-10 d-flex justify-content-between align-items-center">
      <h6 class="fw-bold mb-0">Today Used Devices</h6>
      <button class="btn btn-sm btn-outline-light text-muted border-0">
        <i class="bi bi-three-dots"></i>
      </button>
    </div>
    <div class="card-body">
      <div class="d-flex align-items-center justify-content-between">
        <!-- Chart Wrapper -->
        <div class="position-relative chart-wrapper">
          <div ref="chartDiv" class="chart-container"></div>
          <div class="position-absolute top-50 start-50 translate-middle text-center">
            <div class="fw-bold fs-4">{{ totalDevices }}</div>
            <small class="text-muted">Overall</small>
          </div>
        </div>

        <!-- Device List -->
        <div class="device-list ms-4">
          <div v-for="device in devices" :key="device.name" class="d-flex align-items-center mb-2">
            <span class="badge rounded-pill me-2" :style="{ backgroundColor: device.color }"></span>
            <small class="device-value" :style="{ color: device.color }">{{ device.value }}</small>
            <small class="text-muted ms-1">{{ device.name }}</small>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import * as am5 from '@amcharts/amcharts5';
import * as am5percent from '@amcharts/amcharts5/percent';
import am5themes_Animated from '@amcharts/amcharts5/themes/Animated';
import { ref, onMounted, onUnmounted, computed, watch } from 'vue';

export default {
  name: 'MostUsedDevices',
  setup() {
    const chartDiv = ref(null);
    let root = null;
    let series = null;

    // Reactive data for devices, updated to match the new image's colors
    const devices = ref([
      { name: 'Macbook', value: 70, color: '#3498db' }, // Blue
      { name: 'Keyboard', value: 23, color: '#f1c40f' }, // Yellow
      { name: 'Headphones', value: 7, color: '#e67e22' }, // Orange
    ]);

    const totalDevices = computed(() => {
      return devices.value.reduce((sum, device) => sum + device.value, 0);
    });

    onMounted(() => {
      root = am5.Root.new(chartDiv.value);
      root.setThemes([am5themes_Animated.new(root)]);

      let chart = root.container.children.push(
        am5percent.PieChart.new(root, {
          innerRadius: am5.percent(75),
          startAngle: 180,
          endAngle: 360,
          layout: root.verticalLayout,
        })
      );
      
      series = chart.series.push(
        am5percent.PieSeries.new(root, {
          valueField: 'value',
          categoryField: 'name',
          startAngle: 180,
          endAngle: 360,
          legendLabelText: '',
          legendValueText: '',
        })
      );
      
      // Set slice styling
      series.slices.template.setAll({
        strokeWidth: 5,
        stroke: am5.color(0xffffff),
        cornerRadius: 5,
        fillOpacity: 2,
      });

      // Set colors for each slice from the data
      series.slices.template.adapters.add('fill', (fill, target) => {
        return am5.color(target.dataItem.dataContext.color);
      });
      
      series.data.setAll(devices.value);

      // Animate on load
      series.appear(200, 90);
    });

    onUnmounted(() => {
      if (root) {
        root.dispose();
      }
    });

    // Watch for changes in the reactive data and update the chart
    watch(devices, (newVal) => {
      if (series) {
        series.data.setAll(newVal);
      }
    }, { deep: true });

    return {
      devices,
      totalDevices,
      chartDiv
    };
  }
};
</script>

<style scoped>
.card {
  transition: all 0.3s ease;
}

.card:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 15px rgba(0,0,5,0.1) !important;
}

.chart-wrapper {
  flex-shrink: 0;
  width: 260px;
  height: 100px;
}

.chart-container {
  width: 100%;
  height: 65%;
}

.badge.rounded-pill {
  width: 4px;
  height: 6px;
  padding: 0;
  border-radius: 150% !important;
}

.device-list {
  display: flex;
  flex-direction: column;
}

.device-value {
  font-weight: 500;
}

.text-muted {
  color: #6c757d !important;
}
</style>
