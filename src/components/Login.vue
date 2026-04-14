<template>
  <div class="login-container">
    <el-card class="login-card">
      <img src="@/assets/logo.png" alt="Logo" class="logo">
      <div class="title">网上花店管理系统</div>
      <el-form :model="loginForm" status-icon :rules="rules" ref="loginForm" label-width="0px" class="demo-ruleForm">
        <el-form-item prop="username">
          <el-input v-model="loginForm.username" placeholder="用户名" prefix-icon="el-icon-user"></el-input>
        </el-form-item>
        <el-form-item prop="password">
          <el-input type="password" v-model="loginForm.password" autocomplete="off" placeholder="密码" prefix-icon="el-icon-lock"></el-input>
        </el-form-item>
        <el-form-item>
          <el-button type="primary" @click="submitForm('loginForm')" style="width: 100%;">登 录</el-button>
        </el-form-item>
      </el-form>
    </el-card>
  </div>
</template>

<script>
export default {
  data() {
    return {
       // 这是登录表单的数据绑定对象
      user:'admin',
      paw:'123456',
      loginForm: {
        username: '',
        password: ''
      },
      rules: {
        username: [
          { required: true, message: '请输入用户名', trigger: 'blur' }
        ],
        password: [
          { required: true, message: '请输入密码', trigger: 'blur' }
        ]
      }
    };
  },
  methods: {
    submitForm(formName) {
      this.$refs[formName].validate((valid) => {
        if (valid) {
           if(this.loginForm.username==this.user&&this.loginForm.password==this.paw){
            this.$message.success('登录成功！')
            this.$router.push('/home')
          }else{
          this.$message.error('管理员用户名或密码错误！')
         }
        } else {
          console.log('error submit!!');
          return false;
        }
      });
    }
  }
}
</script>

<style scoped>
.login-container {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  background-color: #d7f4e5;
}

.login-card {
  width: 25%; /* 减小卡片宽度 */
  padding: 15px; /* 减小内边距 */
}

.logo {
  display: block;
  margin: 0 auto 15px; /* 调整logo与下方元素的间距 */
  width: 60px; /* 减小logo宽度 */
  height: 60px; /* 减小logo高度 */
  border-radius: 50%;
}

.title {
  width: 100%;
  height: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  font-weight: bold;
  margin-bottom: 1rem;
  color: #2A7431;
}

.demo-ruleForm {
  text-align: center;
}
</style>