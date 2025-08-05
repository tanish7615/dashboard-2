<template>
  <div class="card h-100 border-0 shadow-sm">
    <div class="card-header bg-white border-0 d-flex justify-content-between align-items-center">
      <div>
        <h6 class="fw-bold mb-0">Employee Performance Ratings</h6>
        <small class="text-muted">At Tur Agency, we're proud of our employees' consistent punctuality and quality work</small>
      </div>
      <button class="btn btn-sm btn-outline-light text-muted border-0">
        <i class="bi bi-three-dots"></i>
      </button>
    </div>
    <div class="card-body">
      <div class="d-flex align-items-baseline mb-4">
        <h2 class="fw-bold mb-0">98%</h2>
      </div>

      <!-- amCharts will render the chart inside this div -->
      <div ref="chartDiv" class="employee-performance-chart"></div>
      
    </div>
  </div>
</template>

<script>
// Import all necessary amCharts modules and Vue reactivity functions
import * as am5 from '@amcharts/amcharts5';
import * as am5xy from '@amcharts/amcharts5/xy';
import am5themes_Animated from '@amcharts/amcharts5/themes/Animated';
import { onMounted, onUnmounted, ref, watch } from 'vue';

export default {
  name: 'EmployeePerformance',
  setup() {
    const chartDiv = ref(null);
    const employees = ref([
      { name: 'Ahsan Tapadar', taskCompleted: 8, presence: 5, meeting: 5 },
      { name: 'Koyes Ahmed', taskCompleted: 10, presence: 8, meeting: 15 },
      { name: 'Washi Bin M.', taskCompleted: 15, presence: 5, meeting: 10 },
      { name: 'Mir Muhsin', taskCompleted: 8, presence: 7, meeting: 15 },
      { name: 'Turja Sen Das', taskCompleted: 15, presence: 7, meeting: 12 }
    ]);

    let root = null;
    let seriesList = []; // Array to hold references to the created series

    // Function to create a series
    const createSeries = (chart, name, field, color) => {
      let series = chart.series.push(
        am5xy.ColumnSeries.new(root, {
          name: name,
          xAxis: chart.xAxes.values[0],
          yAxis: chart.yAxes.values[0],
          valueXField: field,
          categoryYField: 'name',
          stacked: true,
          tooltip: am5.Tooltip.new(root, {
            labelText: '{name}: [bold]{valueX}[/]',
          }),
        })
      );

      series.columns.template.setAll({
        fill: am5.color(color),
        strokeWidth: 0,
        height: am5.percent(70),
        cornerRadiusTR: 10,
        cornerRadiusBR: 10,
      });

      // Set initial data
      series.data.setAll(employees.value);
      return series;
    };

    onMounted(() => {
      // Create root and chart
      root = am5.Root.new(chartDiv.value);
      root.setThemes([am5themes_Animated.new(root)]);

      let chart = root.container.children.push(
        am5xy.XYChart.new(root, {
          panX: false,
          panY: false,
          wheelX: 'none',
          wheelY: 'none',
          layout: root.verticalLayout,
          paddingLeft: 0,
        })
      );

      // Create axes
      let xAxis = chart.xAxes.push(
        am5xy.ValueAxis.new(root, {
          renderer: am5xy.AxisRendererX.new(root, {
            min: 0,
            max: 40,
            step: 5,
            strokeOpacity: 0.1,
            grid: am5xy.Grid.new(root, {
              strokeOpacity: 0.1,
            }),
          }),
        })
      );
      
      let yAxis = chart.yAxes.push(
        am5xy.CategoryAxis.new(root, {
          renderer: am5xy.AxisRendererY.new(root, {
            strokeOpacity: 0,
            minGridDistance: 10,
            cellStartLocation: 0.1,
            cellEndLocation: 0.9,
          }),
          categoryField: 'name',
        })
      );
      yAxis.data.setAll(employees.value);

      // Create the three bar series and store them in an array
      seriesList.push(createSeries(chart, 'Task completed', 'taskCompleted', '#9b59b6'));
      seriesList.push(createSeries(chart, 'Presence', 'presence', '#4a90e2'));
      seriesList.push(createSeries(chart, 'Completed Meeting', 'meeting', '#00b894'));

      // Add legend
      let legend = chart.children.push(am5.Legend.new(root, {
        centerX: am5.percent(50),
        x: am5.percent(50),
        marginTop: 20,
      }));

      legend.data.setAll(chart.series.values);
      
      chart.appear(1000, 100);
    });

    onUnmounted(() => {
      // Dispose the chart to prevent memory leaks
      if (root) {
        root.dispose();
      }
    });
    
    // Watch the reactive employees data and update the chart whenever it changes
    watch(employees, (newEmployees) => {
      if (root && seriesList.length > 0) {
        // Update the data for each series
        seriesList.forEach(series => {
          series.data.setAll(newEmployees);
        });
        
        // Also update the Y-axis categories
        root.yAxes.values[0].data.setAll(newEmployees);
      }
    }, { deep: true });

    return { chartDiv, employees };
  }
};
</script>

<style scoped>
/* Scoped styles to match the original component's appearance */
.card {
  min-width: 400px;
}

.employee-performance-chart {
  width: 100%;
  height: 250px; /* Adjust height to fit within the card */
}

/* Hide the static progress bar elements from the original code */
.progress-scale, .progress {
    display: none;
}
</style>
2
