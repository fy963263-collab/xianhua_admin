<template>
  <div class="list">
    <!-- 面包屑导航区域 -->
    <el-breadcrumb separator-class="el-icon-arrow-right">
      <el-breadcrumb-item :to="{ path: '/home' }">首页</el-breadcrumb-item>
      <el-breadcrumb-item>售后订单</el-breadcrumb-item>
      <el-breadcrumb-item>列表</el-breadcrumb-item>
    </el-breadcrumb>

    <!-- 卡片视图区域 -->
    <el-card>
      <!-- 用户列表区域 -->
      <el-table :data="dataList" border stripe>
        <el-table-column align="center" type="index"></el-table-column>
        <el-table-column align="center" label="商品图片">
          <template slot-scope="scope">
            <img v-if="scope.row.imgs[0]" class="img" @click="addImg(scope.row.imgs[0])" :src="scope.row.imgs[0]" />
            <span v-else>{{ scope.row.key }}</span>
          </template>
        </el-table-column>
           <!-- 自定义列 -->
      <el-table-column label="订单信息" width="280px">
        <template v-slot:default="scope">
          <div>
            <p style="line-height: 0.6rem; font-size:0.8rem;"><strong><span class="xianhua_xq">下单用户：</span></strong><span class="xq_text">{{ scope.row.phone }}</span></p>
            <p style="line-height: 0.6rem; font-size:0.8rem;"><strong><span class="xianhua_xq">订单编号：</span></strong><span class="xq_text">{{ scope.row.bianhao }}</span></p>
            <p style="line-height: 0.6rem; font-size:0.8rem;"><strong><span class="xianhua_xq">配送时间：</span></strong><span class="xq_text">{{ scope.row.shijian }}</span></p>
            <p style="line-height: 1rem; font-size:0.8rem;"><strong><span class="xianhua_xq">配送地址：</span></strong><span class="xq_text">{{ scope.row.address }}</span></p>
          </div>
        </template>
      </el-table-column>
        <el-table-column
          align="center"
          label="标题"
          prop="title"
        ></el-table-column>
        <el-table-column align="center" label="购买数量">
          <template slot-scope="scope">
            <span>x{{scope.row.shopNum}}</span>
          </template>
        </el-table-column>
        <el-table-column
          align="center"
          label="鲜花单价"
          prop="money"
        ></el-table-column>
      <el-table-column label="订单状态" width="120">
        <template slot-scope="scope">
          <el-tag v-if="scope.row.is_fahuo == 1&&scope.row.is_queren == 0&&scope.row.after_sales == 1" type="danger">待审核</el-tag>
          <el-tag v-if="scope.row.is_fahuo == 1&&scope.row.after_sales == 3" type="success">已退款</el-tag>
        </template>
      </el-table-column>
        <el-table-column label="操作" width="200px">
          <template slot-scope="scope">
            <!-- 删除按钮 -->
            <el-button
              type="danger"
              icon="el-icon-delete"
              size="mini"
              v-if="scope.row.after_sales==3"
              @click="removeUserById(scope.row.dingdan_id)"
            ></el-button>
  
            <!-- 删除按钮 -->
            <el-button
              type="warning"
              size="mini"
              v-if="scope.row.after_sales==1"
              @click="tongyi(scope.row.dingdan_id)"
            >同意</el-button>

            <el-button
              type="success"
              size="mini"
              v-if="scope.row.after_sales==3"
            >已同意</el-button>

             <el-button
              type="danger"
              size="mini"
              @click="buTongyi(scope.row.dingdan_id)"
              v-if="scope.row.after_sales==1"
            >不同意</el-button>

          </template>
        </el-table-column>
      </el-table>
    </el-card>
  </div>
</template>
<script>
export default {
  data() {
    return {
      dialogImageUrl:"",  // 预览图片地址
      showImg:false,  //预览图片的影藏和显示
      dataList: [],
      searchQuery: "", // 搜索
      // 控制修改用户对话框的显示与隐藏
      editDialogVisible: false,
      editForm: [],
    };
  },
  created() {
    this.getAfterSales();
  },
  methods: {
    // 获取售后订单
    async getAfterSales() {
      const { data: res } = await this.$http.get("getAfterSales");
       // if (res.meat.status !== 200) return this.$message.error(res.meta.msg)
      const result = res.list.map(item => {
      let parsedImgs = [];
      try {
        parsedImgs = JSON.parse(item.imgs);
      } catch (e) {
        console.error('Failed to parse imgs:', item.imgs);
        parsedImgs = []; // 或者设置一个默认值
      }
       return {
       ...item,
       imgs: parsedImgs
     };
     });
      this.dataList = result;
      console.log(result);
    },

    // 点击预览图片
    addImg(img){
      console.log(img)
      this.dialogImageUrl=img
      this.showImg = true
    },

    // 关闭修改对话框
    editDialogClosed() {
      this.$refs.editFormRef.resetFields();
    },

    // 删除
    // 根据Id删除对应的用户信息
    async removeUserById(dingdan_id) {
      // 弹框询问用户是否删除数据
      const confirmResult = await this.$confirm(
        "是否要删除?",
        "提示",
        {
          confirmButtonText: "确定",
          cancelButtonText: "取消",
          type: "warning",
        }
      ).catch((err) => err);

      // 如果用户确认删除，则返回值为字符串 confirm
      // 如果用户取消了删除，则返回值为字符串 cancel
      // console.log(confirmResult)
      if (confirmResult !== "confirm") {
        return this.$message.info("已取消删除");
      }

      const { data: res } = await this.$http.get("delOrder", {
        params: {
          dingdan_id,
        },
      });
      console.log(res.data);
      this.$message.success("删除成功！");
      this.getAfterSales();
    },


   // 同意
    async tongyi(dingdan_id) {
      // 弹框询问用户是否删除数据
      const confirmResult = await this.$confirm(
        "是否同意?",
        "提示",
        {
          confirmButtonText: "确定",
          cancelButtonText: "取消",
          type: "warning",
        }
      ).catch((err) => err);
      if (confirmResult !== "confirm") {
        return this.$message.info("已取消");
      }

      const { data: res } = await this.$http.get("updateAfterSales", {
        params: {
          dingdan_id,
          after_sales:3
        },
      });
      console.log(res.data);
      this.$message.success("操作成功！");
      this.getAfterSales();
    },

   // 不同意
    async buTongyi(dingdan_id) {
      // 弹框询问用户是否删除数据
      const confirmResult = await this.$confirm(
        "是否不同意?",
        "提示",
        {
          confirmButtonText: "确定",
          cancelButtonText: "取消",
          type: "warning",
        }
      ).catch((err) => err);
      if (confirmResult !== "confirm") {
        return this.$message.info("已取消");
      }

      const { data: res } = await this.$http.get("updateAfterSales", {
        params: {
          dingdan_id,
          after_sales:0
        },
      });
      console.log(res.data);
      this.$message.success("操作成功！");
      this.getAfterSales();
    },

  },
};
</script>
<style lang="less" scoped>
.img {
  width: 110px;
  height: 110px;
}

  /* 设置标题文字颜色 */
::v-deep .el-dialog__title {
  color: #2A7431; /* 设置为白色或其他你想要的颜色 */
  font-weight: bold; /* 可选：加粗字体 */
  font-size: 0.8rem;
}

.xianhua_xq{
  color: #2A7431;
}
.xq_text{
  font-size: 0.8rem;
}
</style>