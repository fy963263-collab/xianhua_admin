<template>
  <el-container class="home-container">
    <!-- 头部区域 -->
    <el-header>
      <div>
        <img src="../assets/logo.png" alt="" />
        <span>鲜花商家后台管理系统</span>
      </div>
      <div class="btn">
        <el-button style="margin-right:12px;" type="info" @click="logout">退出</el-button>
      </div>
    </el-header>
    <!-- 页面主体区域 -->
    <el-container>
      <!-- 侧边栏 -->
      <el-aside :width="isCollapse ? '64px' : '200px'">
        <div class="toggle-button" @click="toggleCollapse">|||</div>
        <!-- 侧边栏菜单区域 -->
        
        <el-menu   class="el-menu-vertical"  text-color="#fff" active-text-color="#409EFF" unique-opened :collapse="isCollapse" :collapse-transition="false" router :default-active="activePath">
          <!-- 一级菜单 -->

          <el-submenu index="1">
            <!-- 一级菜单的模板区域 -->
            <template slot="title">
              <!-- 图标 -->
              <i class="iconfont icon-user"></i>
              <!-- 文本 -->
              <span class="guanli">用户管理</span>
            </template>
            <!-- 二级菜单 -->
            <el-menu-item index="/users"  @click="saveNavState('/users')">
              <template slot="title">
                <!-- 图标 -->
                <i class="el-icon-menu"></i>
                <!-- 文本 -->
                <span>账号管理</span>
              </template>
            </el-menu-item>
          </el-submenu>

         <el-submenu index="2">
            <template slot="title">
              <i class="iconfont icon-danju"></i>
              <span class="guanli">鲜花管理</span>
            </template>
            <el-menu-item index="/list"  @click="saveNavState('/list')">
              <template slot="title">
                <i class="el-icon-menu"></i>
                <span>鲜花列表</span>
              </template>
            </el-menu-item>
          </el-submenu>

          <el-submenu index="3">
            <template slot="title">
              <i class="el-icon-document"></i>
              <span class="guanli">分类管理</span>
            </template>
            <el-menu-item index="/fenlei"  @click="saveNavState('/fenlei')">
              <template slot="title">
                <i class="el-icon-menu"></i>
                <span>订单列表</span>
              </template>
            </el-menu-item>
          </el-submenu>

          <el-submenu index="4">
            <!-- 一级菜单的模板区域 -->
            <template slot="title">
              <!-- 图标 -->
              <i class="el-icon-document"></i>
              <!-- 文本 -->
              <span class="guanli">订单管理</span>
            </template>
            <!-- 二级菜单 -->
            <el-menu-item index="/order"  @click="saveNavState('/order')">
              <template slot="title">
                <!-- 图标 -->
                <i class="el-icon-menu"></i>
                <!-- 文本 -->
                <span>订单列表</span>
              </template>
            </el-menu-item>
          </el-submenu>
 
          <el-submenu index="7">
            <!-- 一级菜单的模板区域 -->
            <template slot="title">
              <!-- 图标 -->
              <i class="el-icon-document"></i>
              <!-- 文本 -->
              <span class="guanli">售后订单</span>
            </template>
            <!-- 二级菜单 -->
            <el-menu-item index="/AfterSales"  @click="saveNavState('/AfterSales')">
              <template slot="title">
                <!-- 图标 -->
                <i class="el-icon-menu"></i>
                <!-- 文本 -->
                <span>订单列表</span>
              </template>
            </el-menu-item>
          </el-submenu>

          <el-submenu index="5">
            <!-- 一级菜单的模板区域 -->
            <template slot="title">
              <!-- 图标 -->
              <i class="el-icon-chat-dot-square"></i>
              <!-- 文本 -->
              <span class="guanli">评论管理</span>
            </template>
            <!-- 二级菜单 -->
            <el-menu-item index="/pinglun"  @click="saveNavState('/pinglun')">
              <template slot="title">
                <!-- 图标 -->
                <i class="el-icon-menu"></i>
                <!-- 文本 -->
                <span>评论列表</span>
              </template>
            </el-menu-item>
          </el-submenu>

          <el-submenu index="6">
            <!-- 一级菜单的模板区域 -->
            <template slot="title">
              <!-- 图标 -->
              <i class="el-icon-trophy"></i>
              <!-- 文本 -->
              <span class="guanli">数据分析</span>
            </template>
            <!-- 二级菜单 -->
            <el-menu-item index="/luck"  @click="saveNavState('/luck')">
              <template slot="title">
                <!-- 图标 -->
                <i class="el-icon-menu"></i>
                <!-- 文本 -->
                <span>分析列表</span>
              </template>
            </el-menu-item>
          </el-submenu>

        </el-menu>
      </el-aside>
      <!-- 右侧内容主体 -->
      <el-main>
        <!-- 路由占位符 -->
        <router-view></router-view>
      </el-main>
    </el-container>
  </el-container>
</template>

<script>
export default {
  data() {
    return {
      // 左侧菜单数据
      menulist: [],
      iconsObj: {
        125: 'iconfont icon-user',
        103: 'iconfont icon-tijikongjian',
        101: 'iconfont icon-shangpin',
        102: 'iconfont icon-danju',
        145: 'iconfont icon-baobiao',
      },
      // 是否折叠
      isCollapse: false,
      // 被激活的链接地址
      activePath: '',
    }
  },
  created() {
    // this.activePath = window.sessionStorage.getItem('activePath')
  },
  methods: {
    logout() {
      // window.sessionStorage.clear()
      this.$router.push('/login')
    },

    // 点击按钮，切换菜单的折叠与展开
    toggleCollapse() {
      this.isCollapse = !this.isCollapse
    },
    // 保存链接的激活状态
    saveNavState(activePath) {
      window.sessionStorage.setItem('activePath', activePath)
      this.activePath = activePath
    },
  },
}
</script>

<style lang="less" scoped>
.home-container {
  height: 100%;
}
.el-header {
  background-color: #CFD9D1;
  display: flex;
  justify-content: space-between;
  padding-left: 0;
  align-items: center;
  color: #fff;
  font-size: 20px;
  // padding: 15px 0;
  height: 80px !important;
  > div {
    display: flex;
    align-items: center;
    span {
      margin-left: 15px;
    }
  }
  img {
    width: 60px;
    height: 60px;
    border-radius: 100%;
    margin: 15px 0px 15px 15px;
  }
}

.el-aside {
  background-color: #CFD9D1;
  .el-menu {
    border-right: none;
  }
}

.el-main {
  background-color: #eaedf1;
}

.iconfont {
  margin-right: 10px;
}

.toggle-button {
  background-color: #CFD9D1;
  font-size: 10px;
  line-height: 24px;
  // color: #fff;
  text-align: center;
  letter-spacing: 0.2em;
  cursor: pointer;
}



/* 整个菜单背景 */
.el-menu-vertical {
  background-color: #CFD9D1 !important;
  color: #2A7431 !important;
}

/* 子菜单项默认文字颜色 */
.el-menu-vertical .el-menu-item,
.el-menu-vertical .el-submenu__title {
  color: #2A7431 !important;
}

/* 在子菜单项悬停背景和字体色 */
.el-menu-vertical .el-menu-item:hover,
.el-menu-vertical .el-submenu__title:hover {
  background-color: #2A7431 !important;
  color: #ffffff !important;
}

/* 当前激活的菜单项背景和文字颜色 */
.el-menu-vertical .el-menu-item.is-active {
  background: linear-gradient(90deg, #449E4C, #2A7431) !important;  //子菜单激活状态的背景色
  color: #fff !important;
}

/* 子菜单展开后的背景色（可选） */
.el-menu-vertical .el-submenu .el-menu {
  background-color: #CFD9D1 !important;
}

// 菜单标题的文字颜色
.guanli{
  color: #2A7431 !important;
  // background-color: #CFD9D1 !important;
}
</style>
