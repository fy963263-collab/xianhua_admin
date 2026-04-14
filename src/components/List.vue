<template>
  <div class="list">
    <!-- 面包屑导航区域 -->
    <el-breadcrumb separator-class="el-icon-arrow-right">
      <el-breadcrumb-item :to="{ path: '/home' }">首页</el-breadcrumb-item>
      <el-breadcrumb-item>鲜花管理</el-breadcrumb-item>
      <el-breadcrumb-item>列表</el-breadcrumb-item>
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
            @clear="getDataList()"
          >
            <el-button
              slot="append"
              icon="el-icon-search"
              @click="getUserSearch"
            ></el-button>
          </el-input>
        </el-col>
        <el-col :span="4">
          <el-button type="primary" @click="dialogVisible = true"
            >添加鲜花</el-button
          >
        </el-col>
      </el-row>

      <!-- 用户列表区域 -->
      <el-table :data="dataList" border stripe>
        <el-table-column align="center" type="index"></el-table-column>

        <el-table-column label="类别" width="120" align="center">
          <template #default="scope">
            {{ categoryMap[scope.row.fenlei_id] || "未知分类" }}
          </template>
        </el-table-column>

        <el-table-column label="商品信息" width="260">
          <!-- 可根据需要调整宽度 -->
          <template v-slot:default="scope">
            <div class="product-item">
              <!-- 左侧图片 -->
              <div class="product-image">
                <el-image
                  v-if="scope.row.imgs && scope.row.imgs.length > 0"
                  :src="scope.row.imgs[0]"
                  :preview-src-list="scope.row.imgs"
                  fit="cover"
                  style="width: 90px; height: 90px; border-radius: 4px"
                ></el-image>
                <div v-else class="no-image">暂无图片</div>
              </div>

              <!-- 右侧文字信息 -->
              <div class="product-info">
                <p class="title">
                  <strong>{{ scope.row.title }}</strong>
                </p>
                <p class="subtitle">{{ scope.row.subtitle }}</p>
                <p class="price">
                  <strong>￥{{ scope.row.money }}</strong>
                </p>
                <p class="sales">销量：{{ scope.row.sales }}</p>
              </div>
            </div>
          </template>
        </el-table-column>

        <!-- 自定义列：包含鲜花价格、简介和销量 -->
        <el-table-column label="详细信息" width="280px">
          <template v-slot:default="scope">
            <div>
              <p style="line-height: 1rem">
                <strong><span class="xianhua_xq">描述：</span></strong
                ><span class="xq_text">{{ scope.row.jianjie }}</span>
              </p>
              <p style="line-height: 0.6rem">
                <strong><span class="xianhua_xq">花材：</span></strong
                ><span class="xq_text">{{ scope.row.material }}</span>
              </p>
              <p style="line-height: 0.6rem">
                <strong><span class="xianhua_xq">包装：</span></strong
                ><span class="xq_text">{{ scope.row.pack }}</span>
              </p>
              <p style="line-height: 0.6rem">
                <strong><span class="xianhua_xq">尺寸：</span></strong
                ><span class="xq_text">{{ scope.row.size }}</span>
              </p>
            </div>
          </template>
        </el-table-column>

        <el-table-column
          width="60"
          align="center"
          label="库存"
          prop="inventory"
        ></el-table-column>

        <!-- 推荐状态列 -->
        <el-table-column label="推荐状态" width="120">
          <template slot-scope="scope">
            <el-tag v-if="scope.row.isTuijian == 1" type="success">推荐</el-tag>
            <el-tag v-else type="danger">未推荐</el-tag>
          </template>
        </el-table-column>

        <!-- 是否新品 -->
        <el-table-column label="是否新品" width="120">
          <template slot-scope="scope">
            <el-tag v-if="scope.row.for_teacher == 1" type="success"
              >新品</el-tag
            >
            <el-tag v-else type="danger">普通款</el-tag>
          </template>
        </el-table-column>

        <el-table-column label="操作" width="150px">
          <template slot-scope="scope">
            <!-- 修改按钮 -->
            <el-button
              type="primary"
              icon="el-icon-edit"
              size="mini"
              @click="showEditDialog(scope.row)"
            ></el-button>
            <!-- 删除按钮 -->
            <el-button
              type="danger"
              icon="el-icon-delete"
              size="mini"
              @click="removeUserById(scope.row.goods_id)"
            ></el-button>
          </template>
        </el-table-column>
      </el-table>
    </el-card>

    <!-- 添加鲜花弹出对话框 -->
    <el-dialog
      title="添加鲜花"
      :visible.sync="dialogVisible"
      @opened="onEditDialogOpened"
      ref="editDialog"
      class="fix-dialog-scroll"
      width="66%"
    >
      <el-form :model="form" ref="flowerForm" label-width="100px">
        <!-- 统一设置 label 宽度 -->

        <!-- 第一行：鲜花名称 + 鲜花分类 -->
        <el-row :gutter="20">
          <el-col :span="12">
            <el-form-item
              label="鲜花名称"
              prop="title"
              required
              class="highlight-label"
            >
              <el-input
                v-model="form.title"
                placeholder="如：进口蓝玫瑰"
              ></el-input>
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="鲜花分类" prop="fenlei_id" required>
              <el-select
                v-model="form.fenlei_id"
                placeholder="请选择类型..."
                style="width: 100%"
              >
                <el-option
                  v-for="item in tableList"
                  :key="item.value"
                  :label="item.text"
                  :value="item.fenlei_id"
                ></el-option>
              </el-select>
            </el-form-item>
          </el-col>
        </el-row>

        <!-- 鲜花副标题 -->
        <el-form-item
          label="鲜花副标题"
          prop="subtitle"
          required
          class="highlight-label"
        >
          <el-input
            type="textarea"
            v-model="form.subtitle"
            placeholder="如：蓝色妖姬高端品质。"
          ></el-input>
        </el-form-item>

        <!-- 上传图片 -->
        <!-- :on-remove="handleRemove" 是删除某个图片时候调用 -->
        <el-form-item
          label="鲜花主图"
          prop="imgs"
          required
          class="highlight-label"
        >
          <el-upload
            action="http://127.0.0.1:5000/upload"
            list-type="picture-card"
            :on-success="uploadSuccess"
            :before-upload="uploadBefore"
            :on-preview="handlePictureCardPreview"
            :on-remove="handleRemove"
          >
            <i class="el-icon-plus"></i>
          </el-upload>
          <el-dialog
            :z-index="9999"
            append-to-body
            :modal-append-to-body="false"
            :visible.sync="dialogImageVisible"
          >
            <img width="100%" :src="dialogImageUrl" alt="" />
          </el-dialog>
          <div class="image-tip">建议尺寸：600x600像素，支持png、jpg格式</div>
        </el-form-item>

        <!-- 销售价、原价、库存 -->
        <el-row :gutter="20">
          <el-col :span="8">
            <el-form-item
              label="销售价(元)"
              prop="money"
              required
              class="highlight-label"
            >
              <el-input-number
                v-model="form.money"
                :min="0.01"
              ></el-input-number>
            </el-form-item>
          </el-col>
          <el-col :span="8">
            <el-form-item label="原价(元)" prop="original_price" required>
              <el-input-number
                v-model="form.original_price"
                :min="0.01"
              ></el-input-number>
            </el-form-item>
          </el-col>
          <el-col :span="8">
            <el-form-item label="库存" prop="inventory" required>
              <el-input-number
                v-model="form.inventory"
                :min="0"
              ></el-input-number>
            </el-form-item>
          </el-col>
        </el-row>

        <!-- 销量 -->
        <el-form-item
          label="销量"
          prop="sales"
          required
          class="highlight-label"
        >
          <el-input-number v-model="form.sales" :min="0"></el-input-number>
        </el-form-item>

        <!-- 鲜花简介 -->
        <el-form-item
          label="鲜花简介"
          prop="jianjie"
          required
          class="highlight-label"
        >
          <el-input
            type="textarea"
            v-model="form.jianjie"
            placeholder="如：进口蓝色妖姬，高端品质象征神秘与珍贵。"
          ></el-input>
        </el-form-item>

        <!-- 是否推荐、是否热销、是否新品 -->
        <el-form-item>
          <!-- 使用空字符串作为 label，并应用相同的 label-width -->
          <el-row :gutter="20">
            <el-col :span="8">
              <div class="switch-group">
                <span class="required-star">*</span>
                <span class="switch-label-text">是否推荐</span>
                <span class="switch-side-text">否</span>
                <el-switch
                  v-model="form.isTuijian"
                  active-color="#13ce66"
                  inactive-color="#ff4949"
                  active-value="1"
                  inactive-value="0"
                  @change="handleSwitchChange('isTuijian', form.isTuijian)"
                />
                <span class="switch-side-text">是</span>
              </div>
            </el-col>
            <el-col :span="8">
              <div class="switch-group">
                <span class="required-star">*</span>
                <span class="switch-label-text">适合送给爱人</span>
                <span class="switch-side-text">否</span>
                <el-switch
                  v-model="form.for_lover"
                  active-color="#13ce66"
                  inactive-color="#ff4949"
                  active-value="1"
                  inactive-value="0"
                  @change="handleSwitchChange('for_lover', form.for_lover)"
                />
                <span class="switch-side-text">是</span>
              </div>
            </el-col>
            <el-col :span="8">
              <div class="switch-group">
                <span class="required-star">*</span>
                <span class="switch-label-text">适合送给老师</span>
                <span class="switch-side-text">否</span>
                <el-switch
                  v-model="form.for_teacher"
                  active-color="#13ce66"
                  inactive-color="#ff4949"
                  active-value="1"
                  inactive-value="0"
                  @change="handleSwitchChange('for_teacher', form.for_teacher)"
                />
                <span class="switch-side-text">是</span>
              </div>
            </el-col>
            <el-col :span="8">
              <div class="switch-group">
                <span class="required-star">*</span>
                <span class="switch-label-text">适合送给母亲</span>
                <span class="switch-side-text">否</span>
                <el-switch
                  v-model="form.for_mother"
                  active-color="#13ce66"
                  inactive-color="#ff4949"
                  active-value="1"
                  inactive-value="0"
                  @change="handleSwitchChange('for_mother', form.for_mother)"
                />
                <span class="switch-side-text">是</span>
              </div>
            </el-col>
          </el-row>
        </el-form-item>

        <!-- 花材组成 + 包装方式 -->
        <el-row :gutter="20">
          <el-col :span="12">
            <el-form-item
              label="花材组成"
              prop="material"
              required
              class="highlight-label"
            >
              <el-input
                v-model="form.material"
                placeholder="如：进口蓝色玫瑰，银叶菊"
              ></el-input>
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item
              label="包装方式"
              prop="pack"
              required
              class="highlight-label"
            >
              <el-input
                v-model="form.pack"
                placeholder="如：深蓝色高档礼盒"
              ></el-input>
            </el-form-item>
          </el-col>
        </el-row>

        <!-- 鲜花尺寸 + 鲜花重量 -->
        <el-row :gutter="20">
          <el-col :span="12">
            <el-form-item
              label="鲜花尺寸"
              prop="size"
              required
              class="highlight-label"
            >
              <el-input v-model="form.size" placeholder="20x40cm"></el-input>
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item
              label="鲜花重量(g)"
              prop="weight"
              required
              class="highlight-label"
            >
              <el-input-number
                v-model="form.weight"
                :min="0.01"
              ></el-input-number>
            </el-form-item>
          </el-col>
        </el-row>

        <!-- 规格参数 -->
        <el-form-item
          label="规格参数"
          prop="specs"
          required
          class="highlight-label"
        >
          <el-input
            type="textarea"
            v-model="form.specs"
            placeholder="如：6支装，高度约50cm"
          ></el-input>
        </el-form-item>

        <!-- 花期 -->
        <el-form-item
          label="鲜花花期"
          prop="huaqi"
          required
          class="highlight-label"
        >
          <el-input
            v-model="form.huaqi"
            placeholder="如：每年9月份开放"
          ></el-input>
        </el-form-item>
      </el-form>

      <!-- 对话框底部按钮 -->
      <span slot="footer" class="dialog-footer">
        <el-button @click="dialogVisible = false">取 消</el-button>
        <el-button type="primary" @click="submitForm('flowerForm')"
          >确 定</el-button
        >
      </span>
    </el-dialog>

    <!-- 修改鲜花对话框 -->
    <el-dialog
      title="修改鲜花信息"
      :visible.sync="editDialogVisible"
      width="66%"
      @close="closeModal"
    >
      <el-form :model="editForm" ref="editFlowerForm" label-width="100px">
        <!-- 第一行：鲜花名称 + 鲜花分类 -->
        <el-row :gutter="20">
          <el-col :span="12">
            <el-form-item
              label="鲜花名称"
              prop="title"
              required
              class="highlight-label"
            >
              <!-- 通常名称可修改，若不允许可加 disabled -->
              <el-input
                v-model="editForm.title"
                placeholder="如：进口蓝玫瑰"
                :disabled="false"
              ></el-input>
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item label="鲜花分类" prop="fenlei_id" required>
              <el-select
                v-model="editForm.fenlei_id"
                placeholder="请选择类型..."
                style="width: 100%"
              >
                <el-option
                  v-for="item in tableList"
                  :key="item.fenlei_id"
                  :label="item.text"
                  :value="item.fenlei_id"
                ></el-option>
              </el-select>
            </el-form-item>
          </el-col>
        </el-row>

        <!-- 鲜花副标题 -->
        <el-form-item
          label="鲜花副标题"
          prop="subtitle"
          required
          class="highlight-label"
        >
          <el-input
            type="textarea"
            v-model="editForm.subtitle"
            placeholder="如：蓝色妖姬高端品质。"
          ></el-input>
        </el-form-item>

        <!-- 上传图片 -->
        <el-form-item
          label="鲜花主图"
          prop="imgs"
          required
          class="highlight-label"
        >
          <el-upload
            action="http://127.0.0.1:5000/upload"
            list-type="picture-card"
            :on-success="editUploadSuccess"
            :before-upload="uploadBefore"
            :on-preview="handlePictureCardPreview"
            :on-remove="editHandleRemove"
            :file-list="editImageList"
          >
            <i class="el-icon-plus"></i>
          </el-upload>
          <el-dialog
            :z-index="9999"
            append-to-body
            :modal-append-to-body="false"
            :visible.sync="dialogImageVisible"
          >
            <img width="100%" :src="dialogImageUrl" alt="" />
          </el-dialog>
          <div class="image-tip">建议尺寸：600x600像素，支持png、jpg格式</div>
        </el-form-item>

        <!-- 销售价、原价、库存 -->
        <el-row :gutter="20">
          <el-col :span="8">
            <el-form-item
              label="销售价(元)"
              prop="money"
              required
              class="highlight-label"
            >
              <el-input-number
                v-model="editForm.money"
                :min="0.01"
              ></el-input-number>
            </el-form-item>
          </el-col>
          <el-col :span="8">
            <el-form-item label="原价(元)" prop="original_price" required>
              <el-input-number
                v-model="editForm.original_price"
                :min="0.01"
              ></el-input-number>
            </el-form-item>
          </el-col>
          <el-col :span="8">
            <el-form-item label="库存" prop="inventory" required>
              <el-input-number
                v-model="editForm.inventory"
                :min="0"
              ></el-input-number>
            </el-form-item>
          </el-col>
        </el-row>

        <!-- 销量 -->
        <el-form-item
          label="销量"
          prop="sales"
          required
          class="highlight-label"
        >
          <el-input-number v-model="editForm.sales" :min="0"></el-input-number>
        </el-form-item>

        <!-- 鲜花简介 -->
        <el-form-item
          label="鲜花简介"
          prop="jianjie"
          required
          class="highlight-label"
        >
          <el-input
            type="textarea"
            v-model="editForm.jianjie"
            placeholder="如：进口蓝色妖姬，高端品质象征神秘与珍贵。"
          ></el-input>
        </el-form-item>

        <!-- 是否推荐、热销、新品 -->
        <el-form-item>
          <el-row :gutter="20">
            <el-col :span="8">
              <div class="switch-group">
                <span class="required-star">*</span>
                <span class="switch-label-text">是否推荐</span>
                <span class="switch-side-text">否</span>
                <el-switch
                  v-model="editForm.isTuijian"
                  active-color="#13ce66"
                  inactive-color="#ff4949"
                  active-value="1"
                  inactive-value="0"
                  @change="handleSwitchChange('isTuijian', editForm.isTuijian)"
                />
                <span class="switch-side-text">是</span>
              </div>
            </el-col>
            <el-col :span="8">
              <div class="switch-group">
                <span class="required-star">*</span>
                <span class="switch-label-text">适合送给爱人</span>
                <span class="switch-side-text">否</span>
                <el-switch
                  v-model="editForm.for_lover"
                  active-color="#13ce66"
                  inactive-color="#ff4949"
                  active-value="1"
                  inactive-value="0"
                  @change="handleSwitchChange('for_lover', editForm.for_lover)"
                />
                <span class="switch-side-text">是</span>
              </div>
            </el-col>
            <el-col :span="8">
              <div class="switch-group">
                <span class="required-star">*</span>
                <span class="switch-label-text">适合送给老师</span>
                <span class="switch-side-text">否</span>
                <el-switch
                  v-model="editForm.for_teacher"
                  active-color="#13ce66"
                  inactive-color="#ff4949"
                  active-value="1"
                  inactive-value="0"
                  @change="
                    handleSwitchChange('for_teacher', editForm.for_teacher)
                  "
                />
                <span class="switch-side-text">是</span>
              </div>
            </el-col>
            <el-col :span="8">
              <div class="switch-group">
                <span class="required-star">*</span>
                <span class="switch-label-text">适合送给母亲</span>
                <span class="switch-side-text">否</span>
                <el-switch
                  v-model="editForm.for_mother"
                  active-color="#13ce66"
                  inactive-color="#ff4949"
                  active-value="1"
                  inactive-value="0"
                  @change="
                    handleSwitchChange('for_mother', editForm.for_mother)
                  "
                />
                <span class="switch-side-text">是</span>
              </div>
            </el-col>
          </el-row>
        </el-form-item>

        <!-- 花材组成 + 包装方式 -->
        <el-row :gutter="20">
          <el-col :span="12">
            <el-form-item
              label="花材组成"
              prop="material"
              required
              class="highlight-label"
            >
              <el-input
                v-model="editForm.material"
                placeholder="如：进口蓝色玫瑰，银叶菊"
              ></el-input>
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item
              label="包装方式"
              prop="pack"
              required
              class="highlight-label"
            >
              <el-input
                v-model="editForm.pack"
                placeholder="如：深蓝色高档礼盒"
              ></el-input>
            </el-form-item>
          </el-col>
        </el-row>

        <!-- 鲜花尺寸 + 鲜花重量 -->
        <el-row :gutter="20">
          <el-col :span="12">
            <el-form-item
              label="鲜花尺寸"
              prop="size"
              required
              class="highlight-label"
            >
              <el-input
                v-model="editForm.size"
                placeholder="20x40cm"
              ></el-input>
            </el-form-item>
          </el-col>
          <el-col :span="12">
            <el-form-item
              label="鲜花重量(g)"
              prop="weight"
              required
              class="highlight-label"
            >
              <el-input-number
                v-model="editForm.weight"
                :min="0.01"
              ></el-input-number>
            </el-form-item>
          </el-col>
        </el-row>

        <!-- 规格参数 -->
        <el-form-item
          label="规格参数"
          prop="specs"
          required
          class="highlight-label"
        >
          <el-input
            type="textarea"
            v-model="editForm.specs"
            placeholder="如：6支装，高度约50cm"
          ></el-input>
        </el-form-item>

        <!-- 花期 -->
        <el-form-item
          label="鲜花花期"
          prop="huaqi"
          required
          class="highlight-label"
        >
          <el-input
            v-model="editForm.huaqi"
            placeholder="如：每年9月份开放"
          ></el-input>
        </el-form-item>
      </el-form>

      <!-- 对话框底部按钮 -->
      <span slot="footer" class="dialog-footer">
        <el-button @click="editDialogVisible = false">取 消</el-button>
        <el-button type="primary" @click="editUserInfo('editFlowerForm')"
          >确 定</el-button
        >
      </span>
    </el-dialog>
  </div>
</template>
<script>
export default {
  data() {
    return {
      tableList: [], // 分类列表
      editDialogVisible: false,
      dialogVisible: false, // 添加鲜花对话框
      dialogImageUrl: "", // 单个图片地址
      dialogImageVisible: false,
      fileList: [], // 图片数组
      form: {
        // 添加鲜花数据对象
        title: "", // 名称
        fenlei_id: "", // 鲜花类别
        subtitle: "", // 鲜花副标题
        huaqi: "", // 花期
        imgs: [], // 上传图片地址数组
        money: 0, // 销售价
        jianjie: "", // 简介
        inventory: 0, // 库存
        original_price: 0, // 原价
        sales: 0, // 销量
        specs: "", // 规格参数
        size: "", // 尺寸大小
        weight: "", // 商品重量
        pack: "", // 包装方式
        material: "", // 组成材料
        isTuijian: "0", // 默认不推荐
        for_lover: "0", // 是否适合送给爱人 默认不行
        for_teacher: "0", // 是否适合送给老师 默认不行
        for_mother: "0", // 是否适合送给母亲 默认不行
      },
      dataList: [], // 鲜花商品数组
      searchQuery: "", // 搜索
      // 控制修改用户对话框的显示与隐藏
      editDialogVisible: false, // 修改鲜花对话框
      // 修改数据的对象数据
      editForm: {
        goods_id: null,
        title: "",
        fenlei_id: "",
        subtitle: "",
        imgs: [],
        money: 0,
        original_price: 0,
        inventory: 0,
        sales: 0,
        jianjie: "",
        isTuijian: "0",
        for_lover: "0",
        for_teacher: "0",
        for_mother: "0",
        material: "",
        pack: "",
        size: "",
        weight: 0,
        specs: "",
        huaqi: "",
      },
      editImageList: [], // 修改商品对话框 用于 el-upload 回显图片
    };
  },
  created() {
    this.getDataList();
    this.getClassList(); //获取分类
  },

  // 计算属性，对分类别表的数据进行处理，使能够直接在商品列表中通过fenlei_id来显示列别
  computed: {
    categoryMap() {
      const map = {};
      this.tableList.forEach((item) => {
        map[item.fenlei_id] = item.text;
      });
      return map;
    },
  },

  methods: {
    // 获取分类
    async getClassList() {
      const { data: res } = await this.$http.get("getClassTabs");
      this.tableList = res.list;
    },

    // 当“添加鲜花”对话框打开时的初始化（避免模板中引用未定义的方法）
    onEditDialogOpened() {
      // 重置表单验证状态（如果存在）
      if (this.$refs.flowerForm && this.$refs.flowerForm.resetFields) {
        try {
          this.$refs.flowerForm.resetFields();
        } catch (e) {
          // ignore
        }
      }
      // 清理临时图片相关状态
      this.dialogImageVisible = false;
      this.fileList = [];
      this.form.imgs = [];
    },

    // 添加鲜花时候的是否推荐 新品 热销  开关
    handleSwitchChange(field, value) {
      // console.log(`Field ${field} changed to ${value}`);
      // 在这里可以进行其他操作，例如发送请求更新数据库等
      if (field == "isTuijian") {
        // 是否推荐
        this.form.isTuijian = value;
      } else if (field == "for_lover") {
        // 是否适合送给爱人
        this.form.for_lover = value;
      } else if (field == "for_teacher") {
        // 是否适合送给老师
        this.form.for_teacher = value;
      } else if (field == "for_mother") {
        // 是否适合送给母亲
        this.form.for_mother = value;
      }
    },

    //图片上传成功
    uploadSuccess(res, file) {
      this.imgUrl = URL.createObjectURL(file.raw);
      console.log(res.imgUrl);
      this.form.imgs.push(res.imgUrl); // 将上传的图片保存在图片数组中
      console.log(this.form.imgs);
    },
    //图片上传之前
    uploadBefore(file) {
      let limitMax = 5000 * 1024;
      if (file.size > limitMax) {
        this.$messageTips("大小超出限制");
        return false;
      }
    },

    // 删除某个图片的时候
    handleRemove(file, fileList) {
      console.log(file.response.imgUrl); // 返回的是当前删除的图片的地址
      const index = this.form.imgs.indexOf(file.response.imgUrl); // 找到需要删除的图片地址在数组中的索引
      // 2. 如果找到了（index !== -1），就删除它
      if (index !== -1) {
        this.form.imgs.splice(index, 1); // 从 index 位置删除 1 个元素
      }
      console.log(this.form.imgs);
    },

    handlePictureCardPreview(file) {
      this.dialogImageUrl = file.url;
      this.dialogImageVisible = true;
    },

    //提交
    submitForm(formName) {
      this.$refs[formName].validate(async (valid) => {
        if (valid) {
          // alert('提交成功!');
          // 在此处添加你的逻辑，比如发送数据到服务器
          console.log(this.form);
          this.dialogVisible = false; // 隐藏遮罩
          const { data: res } = await this.$http.get("addData", {
            params: this.form,
          });
          this.$message.success("添加成功！");
          console.log(res);
          // 添加之后重新获取新的数据
          this.getDataList();
          this.form.title = ""; // 名称
          this.form.fenlei_id = ""; // 鲜花类别
          this.form.subtitle = ""; // 鲜花副标题
          this.form.money = 0; // 销售价
          this.form.huaqi = ""; // 花期
          this.form.imgs = []; // 上传图片地址数组
          this.form.jianjie = ""; // 简介
          this.form.inventory = 0; // 库存
          this.form.sales = 0; // 销量
          this.form.original_price = 0; // 原价
          this.form.specs = ""; // 规格参数
          this.form.size = ""; // 尺寸大小
          this.form.weight = ""; // 商品重量
          this.form.pack = ""; // 包装方式
          this.form.material = ""; // 组成材料
          this.form.isTuijian = "0"; // 默认不推荐
          this.form.for_lover = "0"; // 是否适合送给爱人 默认不行
          this.form.for_teacher = "0"; // 是否适合送给老师 默认不行
          this.form.for_mother = "0"; // 是否适合送给母亲 默认不行
        } else {
          console.log("错误的提交!!");
          return false;
        }
      });
    },

    // 获取数据列表
    async getDataList() {
      const { data: res } = await this.$http.get("getData");
      // if (res.meat.status !== 200) return this.$message.error(res.meta.msg)
      const result = res.list.map((item) => {
        let parsedImgs = [];
        try {
          parsedImgs = JSON.parse(item.imgs);
        } catch (e) {
          console.error("Failed to parse imgs:", item.imgs);
          parsedImgs = []; // 或者设置一个默认值
        }
        return {
          ...item,
          imgs: parsedImgs,
        };
      });
      this.dataList = result;
      console.log(result);
    },

    // 推荐切换
    change(item) {
      console.log(item.isTuijian);
      this.editForm = item;
      this.editForm.isTuijian = item.isTuijian;
      this.editUserInfo();
    },

    // // 关闭修改对话框
    // editDialogClosed() {
    //   this.$refs.editFormRef.resetFields();
    // },
    // // 修改
    // showEditDialog(obj) {
    //   console.log(obj);
    //   this.editForm = obj;
    //   this.editDialogVisible = true;
    // },

    // 点击修改的时候
    showEditDialog(row) {
      console.log(row);
      // 假设 row 是当前行数据
      this.editForm = { ...row };
      console.log(this.editForm, "123");
      // 处理 imgs 字段：如果是字符串，转为数组
      let imgsArray = [];
      if (typeof row.imgs === "string") {
        try {
          imgsArray = JSON.parse(row.imgs);
        } catch (e) {
          imgsArray = [];
        }
      } else if (Array.isArray(row.imgs)) {
        imgsArray = row.imgs;
      }

      // 设置 el-upload 的 file-list 格式
      this.editImageList = imgsArray.map((url, index) => ({
        name: `image_${index}.jpg`,
        url: url,
      }));

      this.editDialogVisible = true; // 显示修改对话框
    },

    // 编辑时上传图片成功
    editUploadSuccess(res, file) {
      // this.editForm.imgs = fileList.map(item => item.url || item.response?.url);
      this.imgUrl = URL.createObjectURL(file.raw);
      console.log(res.imgUrl);
      this.editForm.imgs.push(res.imgUrl); // 将上传的图片保存在图片数组中
      console.log(this.editForm.imgs);
    },

    // 编辑时删除图片
    editHandleRemove(file, fileList) {
      // this.editForm.imgs = fileList.map(item => item.file.response.imgUrl || item.response?.file.response.imgUrl);
      console.log(file.url); // 返回的是当前删除的图片的地址
      const index = this.editForm.imgs.indexOf(file.url); // 找到需要删除的图片地址在数组中的索引
      // 2. 如果找到了（index !== -1），就删除它
      if (index !== -1) {
        this.editForm.imgs.splice(index, 1); // 从 index 位置删除 1 个元素
      }
      console.log(this.editForm.imgs);
    },

    // 关闭修改对话框
    closeModal() {
      this.editDialogVisible = false; // 关闭遮罩
      this.editImageList = []; // 遮罩关闭的时候 清空图片展示的数组，防止再次点开编辑回显图片的时候出现图片重影
    },

    // 删除
    async removeUserById(goods_id) {
      // 弹框询问用户是否删除数据
      const confirmResult = await this.$confirm(
        "此操作将会删除该鲜花, 是否继续?",
        "提示",
        {
          confirmButtonText: "确定",
          cancelButtonText: "取消",
          type: "warning",
        },
      ).catch((err) => err);

      // 如果用户确认删除，则返回值为字符串 confirm
      // 如果用户取消了删除，则返回值为字符串 cancel
      // console.log(confirmResult)
      if (confirmResult !== "confirm") {
        return this.$message.info("已取消删除");
      }
      const { data: res } = await this.$http.get("delXianhua", {
        params: {
          goods_id,
        },
      });
      console.log(res.data);
      this.$message.success("删除成功！");
      this.getDataList();
    },

    // 确认修改
    async editUserInfo() {
      const { data: res } = await this.$http.post("updateData", this.editForm);
      console.log(res);
      // 关闭对话框
      this.editDialogVisible = false;
      this.$message.success("修改成功！");
      this.getDataList();
    },

    // 搜索
    async getUserSearch() {
      const { data: res } = await this.$http.get("searchSaixuan", {
        params: {
          title: this.searchQuery,
          currentIndex: 0, // 类型的索引
          currentIndex2: 0, // 排序的索引
        },
      });
      const result = res.list.map((item) => {
        let parsedImgs = [];
        try {
          parsedImgs = JSON.parse(item.imgs);
        } catch (e) {
          console.error("Failed to parse imgs:", item.imgs);
          parsedImgs = []; // 或者设置一个默认值
        }
        return {
          ...item,
          imgs: parsedImgs,
        };
      });
      this.dataList = result;
      console.log(result);
    },
  },
};
</script>
<style lang="less" scoped>
// 列表中 左侧图片 右侧鲜花信息的样式布局
.product-item {
  display: flex;
  align-items: center; /* 居中对齐 */
  gap: 12px; /* 左右间距 */
}

.product-image {
  flex-shrink: 0; /* 防止图片被压缩 */
  width: 90px;
  height: 90px;
}

.product-image .no-image {
  width: 90px;
  height: 90px;
  background-color: #f0f0f0;
  border: 1px dashed #ccc;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
  color: #999;
}

.product-info {
  height: 100px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  text-align: left;
  line-height: 1.5;
  // border: 1px solid red;
}

.product-info .title {
  margin: 0;
  font-size: 16px;
  color: #333;
}

.product-info .subtitle {
  margin: 0;
  font-size: 14px;
  color: #666;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  max-width: 300px;
}

.product-info .price {
  margin: 0;
  font-size: 15px;
  color: #e4393c;
  font-weight: bold;
}

.product-info .sales {
  margin: 0;
  font-size: 13px;
  color: #999;
}

.image-tip {
  font-size: 12px; /* 小一点的字体 */
  color: #999; /* 灰色文字，类似提示色 */
  margin-top: 5px; /* 与上传组件有一点间距 */
  line-height: 1.2;
}

/* 使用 ::v-deep 来确保能够覆盖 El Dialog 的默认样式 */
::v-deep .el-dialog {
  /* 设置圆角 */
  border-radius: 16px; /* 圆角大小可以根据需要调整 */
  /* 如果想要添加边框，可以取消下面注释并根据需求调整 */
  /* border: 2px solid #409EFF; */
}

/* 修改 dialog 标题栏背景色 */
::v-deep .el-dialog__header {
  color: #2a7431;
  background-color: #cfd9d1; /* 蓝色背景，可自定义 */
  padding: 10px 20px;
  border-bottom: 1px solid #ddd;
  border-top-left-radius: 16px; /* 圆角大小可以根据需要调整 */
  border-top-right-radius: 16px; /* 圆角大小可以根据需要调整 */
}

/* 设置标题文字颜色 */
::v-deep .el-dialog__title {
  color: #2a7431; /* 设置为白色或其他你想要的颜色 */
  font-weight: bold; /* 可选：加粗字体 */
  font-size: 0.8rem;
}

/* 统一控制开关组样式 */
.switch-group {
  display: flex;
  align-items: center;
  font-size: 14px;
}

.required-star {
  color: red;
  margin-right: 4px;
}

.switch-label-text {
  font-weight: 500;
  color: #333;
  margin-right: 8px;
}

.switch-side-text {
  font-size: 12px;
  color: #999;
  margin: 0 4px;
}

.switch-group .el-switch {
  margin: 0 2px;
}

.image-tip {
  font-size: 12px;
  color: #999;
  margin-top: 5px;
}

/* 使用深度选择器修改 label 标题的对齐方式  改为左对齐 */
::v-deep .highlight-label .el-form-item__label {
  // background-color: #f0f9eb;
  // padding: 8px 10px;
  border-radius: 4px;
  display: flex;
  // align-items: center;
  // justify-content: flex-start;
}

.xianhua_xq {
  color: #2a7431;
}

.xq_text {
  font-size: 0.8rem;
}
</style>
