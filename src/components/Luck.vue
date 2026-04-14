<template>
  <div class="sales-statistics-container">
    <!-- 订单状态统计 -->
    <el-row :gutter="20" class="order-status">
      <el-col :span="6" v-for="(status, index) in orderStats" :key="index">
        <el-card :class="['status-card', statusClass(index)]">
          <div slot="header">
            <span>{{ status.name }}</span>
            <i :class="statusIcon(index)"></i>
          </div>
          <div class="status-count">{{ status.count }}</div>
        </el-card>
      </el-col>
    </el-row>

    <!-- 销售数据统计 -->
    <el-card class="sales-data-card">
      <div slot="header" class="clearfix_xiaoshou">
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
          <div slot="header" class="clearfix" style="display: flex; justify-content: space-between; align-items: center;">
            <span>订单状态分布</span>
            <el-button-group>      
             <el-button 
              size="mini" 
              :class="{'selected': orderChartType === 'bar'}" 
              type="primary" 
              @click="changeOrderChartType('bar')">柱状图</el-button>
             <el-button 
              size="mini" 
              :class="{'selected': orderChartType === 'line'}" 
              type="primary" 
              @click="changeOrderChartType('line')">折线图</el-button>
             <el-button 
              size="mini" 
              :class="{'selected': orderChartType === 'pie'}" 
              type="primary" 
              style="margin-right:10px;"
              @click="changeOrderChartType('pie')">饼图</el-button>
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
            <el-select style="margin-right:10px;" v-model="sortOrder" placeholder="请选择排序方式" size="mini" @change="updateUserSpendingChartOptions()">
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
       orderChartType: 'bar', // 默认选择的图表类型
      xData: [3, 0, 1, 0], // 对应四个状态：待配送、待收货、已完成、售后
      orderStats: [
        { name: '待配送订单', count: 3, icon: 'el-icon-s-goods' },
        { name: '待收货订单', count: 0, icon: 'el-icon-truck' },
        { name: '已完成订单', count: 1, icon: 'el-icon-check' },
        { name: '售后订单', count: 0, icon: 'el-icon-warning' } // 统一售后状态
      ],
      salesData: [],
      orderChartType: 'bar',
      sortOrder: '0',
      orderStatusChart: null,
      userSpendingChart: null
    };
  },
  computed: {
    sortedSalesData() {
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
    // 获取全部订单数据
    async getDingdan() {
      const { data: res } = await this.$http.get('getDingdan');
      console.log(res.list);

      // ✅ 只统计 after_sales === 0 的有效订单（未退款）
      const result = Object.values(
        res.list.reduce((acc, curr) => {
          if (curr.after_sales !== 0) {
            return acc;
          }
          const { name, tel, shopNum, money } = curr;
          if (!acc[name]) {
            acc[name] = { name, tel, total_shopNum: 0, total_amount: 0 };
          }
          acc[name].total_shopNum += shopNum;
          acc[name].total_amount += money;
          return acc;
        }, {})
      ).map(item => ({
        ...item,
        total_shopNum: item.total_shopNum + '件'
      }));

      this.salesData = result;

      // ✅ 统计订单状态（包含统一售后）
      let pending_shipment = 0;
      let shipped_pending_confirmation = 0;
      let completed_orders = 0;
      let after_sales_total = 0; // 所有 after_sales !== 0 的订单都算在这里

      res.list.forEach(item => {
        if (item.after_sales !== 0) {
          after_sales_total += 1;
        } else {
          if (item.is_fahuo == 0) {
            pending_shipment += 1;
          } else if (item.is_fahuo == 1 && item.is_queren == 0) {
            shipped_pending_confirmation += 1;
          } else if (item.is_fahuo == 1 && item.is_queren == 1) {
            completed_orders += 1;
          }
        }
      });

      // 更新状态
      this.orderStats[0].count = pending_shipment;
      this.orderStats[1].count = shipped_pending_confirmation;
      this.orderStats[2].count = completed_orders;
      this.orderStats[3].count = after_sales_total;
      this.xData = [pending_shipment, shipped_pending_confirmation, completed_orders, after_sales_total];

      this.initOrderStatusChart();
      this.initUserSpendingChart();
    },

    formatAmount(row, column, cellValue) {
      return `￥${cellValue.toFixed(2)}`;
    },

    initOrderStatusChart() {
      this.orderStatusChart = echarts.init(document.getElementById('orderStatusChart'));
      this.updateOrderChartOptions();
    },

    updateOrderChartOptions() {
      const colors = ['#FCA344', '#7875F7', '#4dd808', '#f85022'];

      const option = {
        title: { text: '订单状态分布' },
        tooltip: {},
        xAxis: { 
          type: 'category',
          data: ['待配送', '待收货', '已完成', '售后订单'],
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
            itemStyle: { color: colors[index] },
            label: { show: true, position: 'insideTop', color: '#fff', fontSize: 12 }
          })),
          barWidth: '40%'
        }]
      };

      if (this.orderChartType === 'pie') {
        option.series[0].type = 'pie';
        option.series[0].radius = '50%';
        option.series[0].label = { formatter: '{b}: {c} ({d}%)' };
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
          axisLabel: { formatter: (value) => `￥${value}` }
        },
        series: [{
          name: '金额',
          type: 'bar',
          data: total_amounts.map(value => ({
            value: value,
            itemStyle: { color: unifiedColor },
            label: { 
              show: true, 
              position: 'insideTop', 
              color: '#fff',
              fontSize: 12,
              formatter: (params) => `￥${params.value}`
            }
          }))
        }]
      };
      this.userSpendingChart.setOption(option);
    },

    statusClass(index) {
      const classes = ['orange', 'green', 'purple', 'yellow'];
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

.orange { background: linear-gradient(to right, #FCA344, #FFB96C); border-radius: 0.6rem; }
.green { background: linear-gradient(to right, #7875F7, #A5A1FC); border-radius: 0.6rem; }
.purple { background: linear-gradient(to right, #4dd808, #9bdb7b); border-radius: 0.6rem; }
.yellow { background: linear-gradient(to right, #ff0000, #f95d32); border-radius: 0.6rem; }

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

.clearfix_xiaoshou{
    background-color: #F0F9EB;
  height: 2.5rem;
  display: flex;
  align-items: center;
  color: #2A7431;
  padding-left: 0.8rem;
  font-size: 1rem;
  border-radius: 0.1rem;
  font-weight: bold;
}

.clearfix{
  /* width: 100%; */
  /* border: 1px solid red; */
  background-color: #F0F9EB;
  height: 2.5rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  color: #2A7431;
  padding-left: 0.8rem;
  font-size: 0.8rem;
  border-radius: 0.1rem;
  font-weight: bold;
}

/* 卡片头部样式 */
.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

/* 按钮默认样式 */
.el-button {
  background-color: white;
  color: #606266; /* 文字颜色 */
  border-color: #DCDFE6; /* 边框颜色 */
}

/* 按钮选中时的样式 */
.selected {
  background-color: #409EFF !important; /* 蓝色背景 */
  color: white !important; /* 白色文字 */
  border-color: #409EFF !important; /* 蓝色边框 */
}
</style>