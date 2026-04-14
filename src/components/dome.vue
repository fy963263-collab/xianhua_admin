<template>
  <div class="sales-statistics-container">
    <!-- 订单状态统计 -->
    <el-row :gutter="20" class="order-status">
      <el-col :span="8" v-for="(status, index) in orderStats" :key="index">
        <el-card :class="['status-card', statusClass(index)]">
          <div slot="header" class="clearfix">
            <span>{{ status.name }}</span>
            <i :class="statusIcon(index)"></i>
          </div>
          <div class="status-count">{{ status.count }}</div>
        </el-card>
      </el-col>
    </el-row>

    <!-- 销售数据统计 -->
    <el-card class="sales-data-card">
      <div slot="header" class="clearfix">
        <span>销售数据统计</span>
      </div>
      <el-table :data="sortedSalesData" style="width: 100%">
        <el-table-column prop="tel" label="用户账号"></el-table-column>
        <el-table-column prop="name" label="用户名"></el-table-column>
        <el-table-column
          prop="total_amount"
          label="总消费金额"
          sortable
          :formatter="formatAmount"
          class-name="amount-column"
        ></el-table-column>
        <el-table-column prop="total_shopNum" label="总消费量" sortable class-name="total_shopNum"></el-table-column>
      </el-table>
    </el-card>

    <!-- 图表容器 -->
    <el-row :gutter="20">
      <!-- 订单状态分布图 -->
      <el-col :span="12">
        <el-card class="chart-card">
          <div slot="header" class="clearfix">
            <span>订单状态分布</span>
            <el-button-group>
              <el-button size="mini" type="primary" @click="changeOrderChartType('bar')">柱状图</el-button>
              <el-button size="mini" type="primary" @click="changeOrderChartType('line')">折线图</el-button>
              <el-button size="mini" type="primary" @click="changeOrderChartType('pie')">饼图</el-button>
            </el-button-group>
          </div>
          <div id="orderStatusChart" style="width: 100%; height: 400px;"></div>
        </el-card>
      </el-col>

      <!-- 用户消费金额对比图 -->
      <el-col :span="12">
        <el-card class="chart-card">
          <div slot="header" class="clearfix">
            <span>用户消费金额对比</span>
            <!-- 👇 修改下拉菜单选项 -->
            <el-select v-model="sortOrder" placeholder="请选择排序方式" size="mini" @change="updateUserSpendingChartOptions()">
              <el-option label="不排序" value="0"></el-option>
              <el-option label="金额升序" value="asc"></el-option>
              <el-option label="金额降序" value="desc"></el-option>
            </el-select>
          </div>
          <div id="userSpendingChart" style="width: 100%; height: 400px;"></div>
        </el-card>
      </el-col>
    </el-row>
  </div>
</template>

<script>
import * as echarts from 'echarts';

export default {
  name: 'SalesStatistics',
  data() {
    return {
      xData: [3, 0, 1],
      pending_shipment: 0,
      shipped_pending_confirmation: 0,
      completed_orders: 0,
      orderStats: [
        { name: '待配送订单', count: 3, icon: 'el-icon-s-goods' },
        { name: '待收货订单', count: 0, icon: 'el-icon-truck' },
        { name: '已完成订单', count: 1, icon: 'el-icon-check' }
      ],
      salesData: [
        { tel: 1, name: 'royal', total_amount: 1304.00, total_shopNum: '5件' },
      ],
      orderChartType: 'bar',
      // 👇 修改默认值为 '0' (不排序)
      sortOrder: '0',
      orderStatusChart: null,
      userSpendingChart: null
    };
  },
  computed: {
    sortedSalesData() {
      // 👇 修改排序逻辑，当 sortOrder 为 '0' 时，返回原始顺序
      if (this.sortOrder === '0') {
        return this.salesData;
      }
      return [...this.salesData].sort((a, b) => 
        this.sortOrder === 'asc' ? a.total_amount - b.total_amount : b.total_amount - a.total_amount
      );
    }
  },
  mounted() {
    this.getDingdan();
  },
  methods: {
    async getDingdan() {
      const { data: res } = await this.$http.get('getDingdan');
      console.log(res.list);
    
      const result = Object.values(res.list.reduce((acc, curr) => {
        const { name, tel, shopNum, money } = curr;
        if (!acc[name]) {
          acc[name] = {
            name,
            tel,
            total_shopNum: 0,
            total_amount: 0
          };
        }
        acc[name].total_shopNum += shopNum;
        acc[name].total_amount += money;
        return acc;
      }, {}))
      .map(item => ({
        ...item,
        total_shopNum: item.total_shopNum + '件'
      }));
      
      this.salesData = result;

      let pending_shipment = 0;
      let shipped_pending_confirmation = 0;
      let completed_orders = 0;

      res.list.forEach(item => {
        if (item.is_fahuo == 0) {
            pending_shipment += 1;
        } else if (item.is_fahuo == 1 && item.is_queren == 0) {
            shipped_pending_confirmation += 1;
        } else if (item.is_fahuo == 1 && item.is_queren == 1) {
            completed_orders += 1;
        }
      });

      this.orderStats[0].count = pending_shipment;
      this.orderStats[1].count = shipped_pending_confirmation;
      this.orderStats[2].count = completed_orders;
      this.xData = [pending_shipment, shipped_pending_confirmation, completed_orders];
      console.log(this.xData);

      this.initOrderStatusChart();
      this.initUserSpendingChart();
    },

    formatAmount(row, column, cellValue) {
      return `￥${cellValue}`;
    },

    initOrderStatusChart() {
      this.orderStatusChart = echarts.init(document.getElementById('orderStatusChart'));
      this.updateOrderChartOptions();
    },

    updateOrderChartOptions() {
      const colors = ['#FCA344', '#7875F7', '#4dd808'];

      const option = {
        title: { text: '订单状态分布' },
        tooltip: {},
        xAxis: { 
          type: 'category',
          data: ['待配送', '待收货', '已完成'],
          axisLabel: { color: '#666' }
        },
        yAxis: { 
          name: '订单数量', 
          type: 'value',
          axisLabel: { color: '#666' }
        },
        series: [{
          name: '数量',
          type: this.orderChartType,
          data: this.xData.map((value, index) => ({
            value: value,
            itemStyle: {
              color: colors[index]
            },
            label: { 
              show: true, 
              position: 'insideTop', 
              color: '#fff',
              fontSize: 12
            }
          })),
          barWidth: '40%'
        }]
      };

      if (this.orderChartType === 'pie') {
        option.series[0].type = 'pie';
        option.series[0].radius = '50%';
        option.series[0].label = { 
          formatter: '{b}: {c} ({d}%)' 
        };
        delete option.xAxis;
        delete option.yAxis;
      }

      this.orderStatusChart.setOption(option, true);
    },

    changeOrderChartType(type) {
      this.orderChartType = type;
      this.updateOrderChartOptions();
    },

    initUserSpendingChart() {
      this.userSpendingChart = echarts.init(document.getElementById('userSpendingChart'));
      this.updateUserSpendingChartOptions();
    },

    // 👇 删除了错误放置的 formatter 函数

    updateUserSpendingChartOptions() {
      const sortedData = this.sortedSalesData;
      const total_amounts = sortedData.map(item => item.total_amount);
      const names = sortedData.map(item => item.name);

      const unifiedColor = '#87B645';

      const option = {
        title: { text: '用户消费金额对比' },
        tooltip: {},
        xAxis: { data: names },
        yAxis: {
          name: '消费金额 (元)', 
          axisLabel: {
            // 👇 正确的 formatter 位置：在 axisLabel 内部
            formatter: function(value) {
              return '￥' + value;
            }
          }
        },
        series: [{
          name: '金额',
          type: 'bar',
          data: total_amounts.map(value => ({
            value: value,
            itemStyle: {
              color: unifiedColor
            },
            label: { 
              show: true, 
              position: 'insideTop', 
              color: '#fff',
              fontSize: 12,
              formatter: (params) => {
                return `￥${params.value}`;
              }
            }
          })),
        }]
      };
      this.userSpendingChart.setOption(option);
    },

    statusClass(index) {
      const classes = ['orange', 'green', 'purple'];
      return classes[index];
    },
    statusIcon(index) {
      return this.orderStats[index].icon;
    }
  },
  beforeDestroy() {
    if (this.orderStatusChart) this.orderStatusChart.dispose();
    if (this.userSpendingChart) this.userSpendingChart.dispose();
  }
};
</script>

<style scoped>
/* 样式部分保持不变 */
.sales-statistics-container {
  padding: 20px;
}

.order-status {
  margin-bottom: 20px;
}

.status-card {
  text-align: center;
  color: white;
  font-size: 24px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.orange { background: linear-gradient(to right, #FCA344, #FFB96C); border-radius: 0.6rem;}
.green { background: linear-gradient(to right, #7875F7, #A5A1FC);  border-radius: 0.6rem;}
.purple { background: linear-gradient(to right, #4dd808, #9bdb7b); border-radius: 0.6rem;}

.status-count {
  font-size: 48px;
  margin-top: 20px;
}

.sales-data-card, .chart-card {
  margin-bottom: 20px;
}

::v-deep .el-table thead th {
  background-color: #f0f9eb;
  color: #2A7431;
}

::v-deep .el-table tbody .amount-column .cell {
  color: red;
  font-weight: bold;    
}

::v-deep .el-table tbody .total_shopNum .cell {
  color: #3fb902;
  font-weight: bold;    
}
</style>