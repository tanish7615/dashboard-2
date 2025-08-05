<template>
  <div class="card p-3 shadow-sm">
    <h6 class="mb-3 fw-bold">Income Statistics</h6>
    <div ref="chartDiv" class="chart-container"></div>
  </div>
</template>

<script>
import { onMounted, onUnmounted, ref, watch } from 'vue';
import * as am5 from '@amcharts/amcharts5';
import * as am5xy from '@amcharts/amcharts5/xy';
import am5themes_Animated from '@amcharts/amcharts5/themes/Animated';

export default {
  name: 'IncomeStatistics',
  setup() {
    const chartDiv = ref(null);
    let root = null;
    const data = ref([
      { category: 'Jan', income: 0, expense: 0 },
      { category: 'Feb', income: 6000, expense: 2000 },
      { category: 'Mar', income: 7500, expense: 3500 },
      { category: 'Apr', income: 9000, expense: 4000 },
      { category: 'May', income: 12000, expense: 6000 },
      { category: 'Jun', income: 8000, expense: 2500 },
      { category: 'Jul', income: 7000, expense: 2000 },
      { category: 'Aug', income: 8500, expense: 3500 },
      { category: 'Sep', income: 10000, expense: 4500 },
      { category: 'Oct', income: 9500, expense: 3000 },
      { category: 'Nov', income: 7500, expense: 2500 },
      { category: 'Dec', income: 0, expense: 0 },
    ]);

    const createChart = () => {
      // Dispose of any previous chart to prevent memory leaks
      if (root) {
        root.dispose();
      }

      root = am5.Root.new(chartDiv.value);
      root.setThemes([am5themes_Animated.new(root)]);

      const chart = root.container.children.push(
        am5xy.XYChart.new(root, {
          panX: false,
          panY: false,
          wheelX: 'panX',
          wheelY: 'zoomX',
          layout: root.verticalLayout,
          paddingLeft: 0,
          paddingRight: 0,
        })
      );

      // Create Y-axis
      const yAxis = chart.yAxes.push(
        am5xy.ValueAxis.new(root, {
          renderer: am5xy.AxisRendererY.new(root, {
            minorGridEnabled: true,
            minGridDistance: 40,
            strokeOpacity: 0.1,
          }),
        })
      );

      // Create X-axis
      const xAxis = chart.xAxes.push(
        am5xy.CategoryAxis.new(root, {
          renderer: am5xy.AxisRendererX.new(root, {
            strokeOpacity: 0.1,
            minorGridEnabled: true,
            minGridDistance: 30,
          }),
          categoryField: 'category',
        })
      );
      xAxis.data.setAll(data.value);

      const createSeries = (field, name, color, isDashed = false) => {
        const series = chart.series.push(
          am5xy.ColumnSeries.new(root, {
            name: name,
            xAxis: xAxis,
            yAxis: yAxis,
            valueYField: field,
            categoryXField: 'category',
            stacked: true,
            tooltip: am5.Tooltip.new(root, {
              labelText: '{name}: [bold]{valueY}[/]',
            }),
          })
        );
        series.columns.template.setAll({
          width: am5.percent(60),
          fill: am5.color(color),
          strokeWidth: 2,
          stroke: root.interfaceColors.get('background'),
          strokeOpacity: 1,
          cornerRadiusTL: 10,
          cornerRadiusTR: 10,
          column: am5.RoundedRectangle.new(root, {
            cornerRadiusTopLeft: 10,
            cornerRadiusTopRight: 10,
          }),
        });

        if (isDashed) {
          series.columns.template.set('fillPattern', am5.Pattern.new(root, {
            color: am5.color(color),
            fillOpacity: 1,
            width: 10,
            height: 10,
            diagonalAngle: 45,
            rotation: -45,
          }));
        }

        series.columns.template.states.create('hover', {
          fill: am5.color('#6C63FF'),
        });
        series.data.setAll(data.value);

        return series;
      };

      // Create series
      const incomeSeries = createSeries('income', 'Income', '#9370DB', false);
      const expenseSeries = createSeries('expense', 'Expense', '#6C63FF', true);

      // Add a legend
      const legend = chart.children.push(
        am5.Legend.new(root, {
          marginTop: 20,
          paddingTop: 20,
          layout: root.horizontalLayout,
        })
      );
      legend.data.setAll(chart.series.values);
    };

    onMounted(() => {
      createChart();
    });

    onUnmounted(() => {
      if (root) {
        root.dispose();
      }
    });

    // You can use watch to re-render the chart if the data changes
    watch(data, () => {
      if (root) {
        createChart();
      }
    });

    return { chartDiv, data };
  },
};
</script>

<style scoped>
.card {
  height: 400px;
}
.chart-container {
  height: 100%;
}
</style>
