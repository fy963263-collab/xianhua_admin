<template>
  <div class="list">
    <!-- 面包屑导航区域 -->
    <el-breadcrumb separator-class="el-icon-arrow-right">
      <el-breadcrumb-item :to="{ path: '/home' }">首页</el-breadcrumb-item>
      <el-breadcrumb-item>订单管理</el-breadcrumb-item>
      <el-breadcrumb-item>订单列表</el-breadcrumb-item>
    </el-breadcrumb>

    <!-- 卡片视图区域 -->
    <el-card>
      <!-- 搜索与添加区域 -->
      <el-row :gutter="20">
        <el-col :span="8">
          <el-input
            placeholder="请输入内容"
            v-model="searchQuery"
            clearable
            @clear="getDingdan()"
          >
            <el-button
              slot="append"
              icon="el-icon-search"
              @click="searchOrder"
            ></el-button>
          </el-input>
        </el-col>
        <el-col :span="4">
          <!-- <el-button type="info" plain @click="quchong">一键去重</el-button> -->
        </el-col>
      </el-row>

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
          <el-tag v-if="scope.row.is_fahuo == 0" type="warning">待配送</el-tag>
          <el-tag v-if="scope.row.is_fahuo == 1&&scope.row.is_queren == 0&&scope.row.after_sales == 0" type="primary">待收货</el-tag>
          <el-tag v-if="scope.row.is_fahuo == 1&&scope.row.is_queren == 0&&scope.row.after_sales == 1" type="danger">待审核</el-tag>
          <el-tag v-if="scope.row.is_fahuo == 1&&scope.row.is_queren == 0&&scope.row.after_sales == 3" type="success">已退款</el-tag>
          <el-tag v-if="scope.row.is_fahuo == 1&&scope.row.is_queren == 1" type="success">已完成</el-tag>
        </template>
      </el-table-column>
        <el-table-column label="操作" width="200px">
          <template slot-scope="scope">
            <!-- 删除按钮 -->
            <el-button
              type="danger"
              icon="el-icon-delete"
              size="mini"
              @click="removeUserById(scope.row.dingdan_id)"
            ></el-button>
            <!-- 修改按钮 -->
            <el-button
              type="primary"
              icon="el-icon-edit"
              size="mini"
              @click="showEditDialog(scope.row)"
              v-if="scope.row.is_fahuo==0"
            ></el-button>
            <!-- 删除按钮 -->
            <el-button
              type="warning"
              size="mini"
              v-if="scope.row.is_fahuo==0&&scope.row.after_sales==0"
              @click="chucan(scope.row.dingdan_id)"
            >配送</el-button>

            <el-button
              type="success"
              size="mini"
              v-if="scope.row.is_fahuo==1&&scope.row.is_queren==1"
            >已完成</el-button>

             <el-button
              type="warning"
              size="mini"
              v-if="scope.row.is_fahuo==1&&scope.row.after_sales==1"
            >待退款</el-button>

            <el-button
              type="success"
              size="mini"
              v-if="scope.row.is_fahuo==1&&scope.row.after_sales==3"
            >已退款</el-button>

             <el-button
              type="success"
              size="mini"
              v-if="scope.row.is_fahuo==1&&scope.row.is_queren==0&&scope.row.after_sales==0"
            >待收货</el-button>
          </template>

        </el-table-column>
      </el-table>
    </el-card>

    <!-- 修改 -->
    <el-dialog
      title="修改订单信息"
      :visible.sync="editDialogVisible"
      width="66%"
      @close="editDialogClosed"
    >
      <el-form :model="editForm" ref="editFormRef" label-width="90px">
        <el-form-item label="下单用户">
          <el-input v-model="editForm.tel" disabled></el-input>
        </el-form-item>
        <el-form-item label="购买数量">
          <el-input v-model="editForm.shopNum"></el-input>
        </el-form-item>
        <el-form-item label="鲜花单价">
          <el-input v-model="editForm.money"></el-input>
        </el-form-item>
      </el-form>
      <span slot="footer" class="dialog-footer">
        <el-button @click="editDialogVisible = false">取 消</el-button>
        <el-button type="primary" @click="editUserInfo">确 定</el-button>
      </span>
    </el-dialog>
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
    this.getDingdan();
  },
  methods: {
    // 获取所有订单信息
    async getDingdan() {
      const { data: res } = await this.$http.get("getDingdan");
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
    // 修改
    showEditDialog(obj) {
      console.log(obj);
      this.editForm = obj;
      this.editDialogVisible = true;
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
      this.getDingdan();
    },

    // 确认修改
    async editUserInfo() {
      const { data: res } = await this.$http.get("updateOrder", {
        params: {
          tel: this.editForm.tel,
          shopNum: this.editForm.shopNum,
          money: this.editForm.money,
          dingdan_id: this.editForm.dingdan_id,
        },
      });
      console.log(res);
      // 关闭对话框
      this.editDialogVisible = false;
      this.$message.success("修改成功！");
      this.getDingdan();
    },


   // 配送
    async chucan(dingdan_id) {
      // 弹框询问用户是否删除数据
      const confirmResult = await this.$confirm(
        "是否确认配送?",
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

      const { data: res } = await this.$http.get("updateFahuo", {
        params: {
          dingdan_id
        },
      });
      console.log(res.data);
      this.$message.success("配送成功！");
      this.getDingdan();
    },


    // 搜索
    async searchOrder() {
      const { data: res } = await this.$http.get("searchOrder", {
        params: {
          bianhao: this.searchQuery,
        },
      });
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