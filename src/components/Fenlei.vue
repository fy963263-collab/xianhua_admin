<template>
    <div class="list">
        <!-- 面包屑导航区域 -->
        <el-breadcrumb separator-class="el-icon-arrow-right">
            <el-breadcrumb-item :to="{ path: '/home' }">首页</el-breadcrumb-item>
            <el-breadcrumb-item>分类管理</el-breadcrumb-item>
            <el-breadcrumb-item>分类列表</el-breadcrumb-item>
        </el-breadcrumb>

        <!-- 卡片视图区域 -->
        <el-card>
            <el-button type="primary" @click="openModal(true)">新增分类</el-button>
            <!-- 分类列表区域 -->
            <el-table :data="tableList" border stripe>
                <el-table-column label="序号" type="index"></el-table-column>
                <el-table-column label="分类名称" prop="text"></el-table-column>
                <!-- 新增：分类图标列 -->
                <el-table-column label="分类图标" width="200px">
                    <template slot-scope="scope">
                        <el-image
                            v-if="scope.row.img"
                            :src="scope.row.img"
                            fit="cover"
                            style="width: 50px; height: 50px; border-radius: 4px;"
                            :preview-src-list="[scope.row.img]"
                        ></el-image>
                        <span v-else>无</span>
                    </template>
                </el-table-column>
                <el-table-column label="操作" width="150px">
                    <template slot-scope="scope">
                        <!-- 修改按钮 -->
                        <el-button class="btn-edit-red"  type="primary" icon="el-icon-edit" size="mini" @click="openModal(false,scope.row)"></el-button>
                        <!-- 删除按钮 -->
                        <el-button type="danger" icon="el-icon-delete" size="mini" @click="removeClass(scope.row)"></el-button>
                    </template>
                </el-table-column>
            </el-table>
        </el-card>

        <!-- 新增 & 修改分类内容区域 -->
        <el-dialog :z-index="1" :title="isAdd ? '新增分类' : '修改分类'" :visible.sync="isModal" width="66%" @close="closeModal">
            <el-form :model="formSource" ref="formSourceRef" label-width="90px">
                <el-form-item label="分类名称" label-width="160px" required>
                    <el-input maxlength="6" v-model="className" placeholder="请输入分类名称"></el-input>
                </el-form-item>
                <!-- 新增：上传图片 -->
                <el-form-item label="分类图标" label-width="160px" required>
                    <el-upload
                        action="http://127.0.0.1:5000/upload"
                        list-type="picture-card"
                        :on-success="uploadSuccess"
                        :before-upload="uploadBefore"
                        :on-preview="handlePictureCardPreview"
                        :on-remove="handleRemove"
                        :file-list="fileList"
                        :on-change="handleChange"
                        :class="{ 'hide-upload': fileList.length >= 1 }"
                        >
                        <i class="el-icon-plus"></i>
                        <!-- <img v-if="formSource.img" :src="formSource.img" class="avatar" alt="分类图标" /> -->
                    </el-upload>
                   
                    <div class="upload-tip">支持 JPG/PNG，建议尺寸 100x100，大小 ≤ 2MB</div>
                </el-form-item>
            </el-form>
            <span slot="footer" class="dialog-footer">
                <el-button @click="closeModal">取 消</el-button>
                <el-button type="primary" @click="setClass">确 定</el-button>
            </span>
        </el-dialog>

         <!-- 图片预览对话框 -->
        <el-dialog :z-index="9999" append-to-body :modal-append-to-body="false" :visible.sync="dialogImageVisible">
            <img width="100%" :src="dialogImageUrl" alt="">
        </el-dialog>
        
    </div>
</template>
<script>
export default {
    data() {
        return {
            dialogImageUrl: '',     // 大图预览的 URL
            dialogImageVisible: false, // 控制预览弹窗显示
            hideUploadBtn: false,   // 控制是否隐藏上传按钮
            fileList: [],   // 上传文件列表（最多1个）
            className: '',  // 当前的类名
            uploadUrl: '/api/upload/class-icon', // 新增：上传接口地址，替换为你的实际接口
            isAdd: true, // 是否为新增分类 默认是
            tableList: [], // 表格数据源
            isModal: false, // 控制对话框的显示与隐藏
            formSource: {
                fenlei_id:null,
                text: '',  // 分类名称
                img:"",   // 这个是需要传到数据库的图片地址
            }, // 表单数据
        }
    },
    created() {
        this.getClassList() // 获取分类
    },
    methods: {
        // 获取分类
        async getClassList() {
            const { data: res } = await this.$http.get('getClassTabs')
            this.tableList = res.list
        },

        // 打开弹框
        openModal(type, data) {
            this.isAdd = type
            this.isModal = true
            console.log(data)  // data是修改弹框时候的修改的当前数据
            if (data) {
                // 如果是编辑 那么拿一下编辑的内容
                // this.hideUploadBtn = true   // 隐藏上传按钮
                this.formSource = data
                this.className = data.text
                this.formSource.img = data.img || '' // 回显图片
                // ✅ 关键：把已有图片设置到 fileList，让 el-upload 正确回显
                if (data.img) {
                    this.fileList = [{
                    uid: -1,
                    name: '当前图片',       // 随便起个名字
                    url: data.img          // 必须是完整图片 URL
                 }];
                }
            }
        },

        // 关闭修改对话框
        closeModal() {
            this.isModal = false    // 关闭遮罩
            this.fileList = [];    // 遮罩关闭的时候 清空图片展示的数组
            this.className = ''
            this.formSource = {
                fenlei_id: null,
                text: '',
                img: ''
            }
            // 如果有表单校验，可取消注释
            // this.$refs.formSourceRef?.resetFields()
        },
      
    //图片上传成功
    uploadSuccess(res, file) {
      this.imgUrl = URL.createObjectURL(file.raw); // 这个是图片上传之后显示的地址 blob:http://localhost:8080/7b0b11ce-731e-4015-8740-a4b7318430c4
      this.formSource.img = res.imgUrl;     // 这个是需要传到数据库的图片地址 http://127.0.0.1:5000/image/1754546147432_-382637157_2092157494.png
      this.fileList.push(res.imgUrl) // 将上传的图片保存在图片数组中
      console.log(this.fileList);
    },
    //图片上传之前
    uploadBefore(file) {
      let limitMax = 5000 * 1024;
      if (file.size > limitMax) {
        this.$messageTips("大小超出限制");
        return false;
      }
    },

    // 修改添加分类时的图片预览
    handlePictureCardPreview(file) {
      this.dialogImageUrl = file.url;
      this.dialogImageVisible = true;
    },

    // handleRemove 方法（删除图片后恢复“+”号）
     handleRemove(file, fileList) {
       this.fileList = fileList;
       this.formSource.img = ''; // 清除图片地址
       this.fileList = fileList.slice(-1); // 只保留最后一个
        this.hideUploadBtn = fileList.length >= 1; // 有文件就隐藏按钮
    },
    
    // 上传图片的时候自动触发，判断是否已经有图片了，然后隐藏上传图片按钮
      handleChange(file, fileList) {
        this.fileList = fileList.slice(-1); // 只保留最后一个
        this.hideUploadBtn = fileList.length >= 1; // 有文件就隐藏按钮
      },

        // 修改分类
        async setClass() {
            if (!this.className.trim()) {
                this.$message.warning('请输入分类名称');
                return;
            }
            if (!this.formSource.img) {
                this.$message.warning('请上传分类图片');
                return;
            }

            if (this.isAdd) {
                // 新增分类
                const params = {
                    text: this.className,
                    img: this.formSource.img // 提交图片
                }
                const { data: res } = await this.$http.get('addClassTabs', { params })
                this.isModal = false
                this.getClassList()
                this.$message.success("添加成功！");
            } else {
                // 修改分类
                const params = {
                    text: this.className,
                    img: this.formSource.img, // 提交图片
                    fenlei_id: this.formSource.fenlei_id
                }
                const { data: res } = await this.$http.get('updateClassTabs', { params })
                this.getClassList()
                this.isModal = false
                this.$message.success("修改成功！");
            }
        },
        // 删除分类
        removeClass(data) {
            this.$confirm('此操作将无法恢复, 是否继续?', '提示', {
                confirmButtonText: '确定',
                cancelButtonText: '取消',
                type: 'warning',
            })
                .then(async () => {
                    const { data: res } = await this.$http.get('delClassTabs', {params:{ fenlei_id: data.fenlei_id }})
                    this.getClassList()
                })
                .catch(() => {})
        },
    },
}
</script>
<style lang="less" scoped>
/* 上传组件样式 */
.avatar-uploader {
  text-align: center;
}
.avatar-uploader .el-upload {
  border: 1px dashed #d9d9d9;
  border-radius: 6px;
  cursor: pointer;
  overflow: hidden;
  display: inline-block;
}
.avatar-uploader .el-upload:hover {
  border-color: #409eff;
}
.avatar {
  width: 100px;
  height: 100px;
  display: block;
  object-fit: cover;
  border-radius: 4px;
}
.avatar-uploader-icon {
  font-size: 28px;
  color: #8c939d;
  width: 100px;
  height: 100px;
  line-height: 100px;
  text-align: center;
  border: 1px dashed #d9d9d9;
  border-radius: 6px;
}
.upload-tip {
  font-size: 12px;
  color: #999;
  margin-top: 8px;
}


/* 隐藏上传按钮 */
::v-deep .hide-upload .el-upload--picture-card  {
    display: none !important;
}

.upload-tip {
  font-size: 12px;
  color: #999;
  margin-top: 8px;
}

// 修改按钮颜色
::v-deep .btn-edit-red {
  background-color: #2A7431;
  border-color: #2A7431;
  color: white;
}
</style>