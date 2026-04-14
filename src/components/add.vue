<template>
  <div>
    <el-form ref="data" :model="obj" label-width="80px">
      <el-form-item label="鲜花名称">
        <el-input v-model="obj.title"></el-input>
      </el-form-item>
      <el-form-item label="花语简介">
        <el-input v-model="obj.jianjie"></el-input>
      </el-form-item>
      <el-form-item label="开花花期">
        <el-input v-model="obj.huaqi"></el-input>
      </el-form-item>
      <el-form-item label="鲜花金额">
        <el-input v-model="obj.money"></el-input>
      </el-form-item>
      <el-form-item label="鲜花类型">
        <el-radio-group v-model="obj.num" @change="changeRadio">
          <el-radio :label="0" value="花束">花束</el-radio>
          <el-radio :label="1" value="玫瑰">玫瑰</el-radio>
          <el-radio :label="2" value="百合">百合</el-radio>
          <el-radio :label="3" value="康乃馨">康乃馨</el-radio>
          <el-radio :label="4" value="其它">其它</el-radio>
        </el-radio-group>
      </el-form-item>
      <el-form-item label="鲜花图片">
        <!-- <el-input v-model="obj.img"></el-input> -->
        <el-upload
    class="avatar-uploader"
    action="http://127.0.0.1:5000/upload"
    :show-file-list="false"
    :on-success="uploadSuccess"
    :before-upload="uploadBefore"
    accept="image/*"
   >
   	 <img v-if="imgUrl" :src="imgUrl" class="avatar" />
   	 <i v-else class="el-icon-plus avatar-uploader-icon"></i>
   </el-upload>
      </el-form-item>
      <el-form-item>
        <el-button type="primary" @click="btn">确认添加</el-button>
      </el-form-item>
    </el-form>
  </div>
</template>

<script>
export default {
  data() {
    return {
      obj: {
        img: "", 
        title: "",
        huaqi: "", 
        jianjie: "", 
        num: "", 
        money: ""
      },
       imgUrl:"",
    };
  },
  methods: {
     //图片上传成功
    uploadSuccess(res, file) {
      this.imgUrl = URL.createObjectURL(file.raw);
      this.obj.img = res.imgUrl; // 将图片路劲保存在数据库中
      console.log(this.obj.img)
      console.log(res.imgUrl)
    },
    //图片上传之前
    uploadBefore(file) {
      let limitMax = 5000 * 1024;
      if (file.size > limitMax) {
        this.$messageTips("大小超出限制");
        return false;
      }
    },

    async btn() {
      console.log(this.title);
      const { data: res } = await this.$http.get("addData",{params:this.obj})
      this.$message.success("添加成功！");
       this.$router.push('/list') 
    },

    changeRadio(value){
      console.log(value);
      this.obj.radio=value
    }
  },
};
</script>

<style>
.avatar-uploader {
  width: 200px;
  height: 178px;
  border: 1px dashed gray;
  border-radius: 6px;
  cursor: pointer;
  position: relative;
  overflow: hidden;
}
.avatar-uploader .el-upload:hover {
  border-color: #409eff;
}
.avatar-uploader-icon {
  font-size: 28px;
  color: #8c939d;
  width: 200px;
  height: 178px;
  line-height: 178px;
  text-align: center;
}
.avatar {
  width: 200px;
  height: 178px;
  display: block;
}

</style>