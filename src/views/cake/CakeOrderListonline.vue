<template>
  <div class="cakeCarouslist">
    <!-- 搜索区域 -->
    <el-card class="search-card serchForm">
      <el-form :inline="true" :model="searchForm" class="search-form">
        <el-form-item label="">
          <el-select v-model="searchForm.search_key" placeholder="搜索类型" class="w120" clearable>
            <el-option label="品牌名称" value="name"></el-option>
            <el-option label="品牌详情" value="detail"></el-option>
            <el-option label="编号" value="id"></el-option>
            <el-option label="商品品牌ID" value="brand_id"></el-option>
          </el-select>
        </el-form-item>
        <el-form-item label="">
          <el-input v-model="searchForm.search_val" placeholder="关键词" class="w120"></el-input>
        </el-form-item>
        <el-form-item label="">
          <el-select v-model="searchForm.px_key" placeholder="排序字段" class="w120" clearable>
            <el-option label="编号" value="id"></el-option>
          </el-select>
        </el-form-item>
        <el-form-item label="">
          <el-select v-model="searchForm.px_val" placeholder="排序方式" class="w120" clearable>
            <el-option label="降序" value="desc"></el-option>
            <el-option label="升序" value="asc"></el-option>
          </el-select>
        </el-form-item>
        <el-form-item label="">
          <el-select v-model="searchForm.sh" placeholder="显示状态" class="w120" clearable>
            <el-option label="全部" value="status"></el-option>
            <el-option label="已显示" value="1"></el-option>
            <el-option label="未显示" value="0"></el-option>
          </el-select>
        </el-form-item>
        <el-form-item label="">
          <el-select v-model="searchForm.tuij" placeholder="推荐状态" class="w120" clearable>
            <el-option label="已推荐" value="1"></el-option>
            <el-option label="未推荐" value="0"></el-option>
          </el-select>
        </el-form-item>
        <el-form-item>
          <el-button type="primary" @click="handleSearch()">查询</el-button>
        </el-form-item>
      </el-form>
    </el-card>

    <!-- 表格区域 -->
    <el-card class="search-card">
      <div style="text-align: left; margin-bottom: 20px;">
        <el-button type="danger" size="small" icon="el-icon-delete" v-if="multipleSelection.length > 1" @click="batchDelete()"
          :disabled="multipleSelection.length === 0">批量删除</el-button>
      </div>

      <!-- 编辑品牌弹窗 -->
      <el-dialog :title="dialogTitle" :visible.sync="dialogVisible" width="50%" :before-close="handleClose">
        <div style="width: 80%;margin: auto;">
          <el-form ref="form" :model="form" :rules="formRules" label-width="100px" label-position="left">
            <el-form-item label="品牌名称" prop="name">
              <el-input v-model="form.name" placeholder="请输入品牌名称"></el-input>
            </el-form-item>

            <el-form-item label="品牌详情">
              <el-input v-model="form.detail" type="textarea" :rows="3" placeholder="请输入品牌详情"></el-input>
            </el-form-item>

            <el-form-item label="品牌故事">
              <el-input v-model="form.story" type="textarea" :rows="3" placeholder="请输入品牌故事"></el-input>
            </el-form-item>

                        <el-form-item label="LOGO" style="text-align: left;">
              <el-upload class="avatar-uploader" :show-file-list="false" action="#" :http-request="(opt) => customUpload(opt, 'img')"
                :before-upload="beforeUpload">
                <img v-if="form.img" :src="form.img" class="avatar" style="object-fit: contain;">
                <i v-else class="el-icon-plus avatar-uploader-icon"></i>
              </el-upload>
              <div class="fs12">原图，建议尺寸:200*200,大小：1M以内</div>
            </el-form-item>

            <el-form-item label="LOGO-缩略图" style="text-align: left;">
              <el-upload class="avatar-uploader" :show-file-list="false" action="#" :http-request="(opt) => customUpload(opt, 'logo')"
                :before-upload="beforeUpload">
                <img v-if="form.logo" :src="form.logo" class="avatar" style="object-fit: contain;">
                <i v-else class="el-icon-plus avatar-uploader-icon"></i>
              </el-upload>
              <div class="fs12">缩略图，建议尺寸:200*200,大小：1M以内</div>
            </el-form-item>

            <el-form-item label="排序" prop="px">
              <el-input v-model="form.px" placeholder="请输入排序数字" type="number"></el-input>
            </el-form-item>

            <el-form-item label="是否显示" style="text-align: left;" prop="sh">
              <el-radio-group v-model="form.sh">
                <el-radio label="1">是</el-radio>
                <el-radio label="0">否</el-radio>
              </el-radio-group>
            </el-form-item>

            <el-form-item label="是否推荐" style="text-align: left;" prop="tuij">
              <el-radio-group v-model="form.tuij">
                <el-radio label="1">是</el-radio>
                <el-radio label="0">否</el-radio>
              </el-radio-group>
            </el-form-item>
          </el-form>
        </div>
        <span slot="footer" class="dialog-footer" style="display: block;text-align: center;">
          <el-button @click="dialogVisible = false">取 消</el-button>
          <el-button type="primary" @click="submitForm()" :loading="submitLoading">确 定</el-button>
        </span>
      </el-dialog>

      <el-table ref="multipleTable" :data="tableData" border tooltip-effect="dark" style="width: 100%"
        @selection-change="handleSelectionChange" v-loading="tableLoading" stripe
          :header-cell-style="{ background: '#f5f7fa', color: '#606266', fontWeight: 'bold' }">

        <el-table-column type="selection" width="55"></el-table-column>

        <el-table-column label="编号" width="80" prop="id" align="center"></el-table-column>

        <el-table-column label="LOGO" width="120" align="center">
          <template slot-scope="scope">
            <img :src="scope.row.logo" style="height: 50px;" alt="" v-if="scope.row.logo">
            <span v-else>暂无LOGO</span>
          </template>
        </el-table-column>

        <el-table-column label="品牌名称" align="center" min-width="220" >
          <template slot-scope="scope">
            {{ scope.row.name }}
          </template>
        </el-table-column>

        <!-- <el-table-column label="品牌详情" align="center">
          <template slot-scope="scope">
            {{ scope.row.detail || '-' }}
          </template>
        </el-table-column> -->

        <el-table-column label="排序" min-width="120" align="center">
          <template slot-scope="scope">
            <el-input v-model="scope.row.px" size="mini" @change="handleSortChange(scope.row)" type="number">
            </el-input>
          </template>
        </el-table-column>

        <el-table-column label="显示状态" min-width="100" align="center">
          <template slot-scope="scope">
            <el-switch v-model="scope.row.sh" :active-value="1" :inactive-value="0"
              @change="handleStatusChange(scope.row, 'sh')">
            </el-switch>
          </template>
        </el-table-column>

        <el-table-column label="推荐状态" min-width="100" align="center">
          <template slot-scope="scope">
            <el-switch v-model="scope.row.tuij" :active-value="1" :inactive-value="0"
              @change="handleStatusChange(scope.row, 'tuij')">
            </el-switch>
          </template>
        </el-table-column>

        <el-table-column label="操作" min-width="160" align="center">
          <template slot-scope="scope">
            <el-button size="mini" type="primary" @click="handleEdit(scope.row)">修改</el-button>
            <el-button size="mini" type="danger" @click="handleDelete(scope.row)">删除</el-button>
          </template>
        </el-table-column>
      </el-table>

      <!-- 分页 -->
      <div class="pagination">
        <el-pagination @size-change="handleSizeChange" @current-change="handleCurrentChange"
          :current-page="pageInfo.current_page" :page-sizes="[10, 20, 50, 100]" :page-size="pageInfo.per_page"
          layout="total, sizes, prev, pager, next, jumper" :total="pageInfo.total">
        </el-pagination>
      </div>
    </el-card>
  </div>
</template>

<script>

import axios from 'axios'
import { GLOBAL_CONFIG } from '@/config/global'
import {
  hpBrandList,
  getHpBrand,
  editHpBrand,
  delHpBrand,
  pxHpBrand,
  switchHpBrand
} from '@/api/modules/login'

export default {
  name: 'CakeHpBrand',
  data() {
    return {
      searchForm: {
        search_key: '',
        search_val: '',
        px_key: '',
        px_val: '',
        sh: 'status',
        tuij: '',
        page: 1,
        limit: 10
      },
      dialogTitle: '修改品牌',
      submitLoading: false,
      tableLoading: false,
      dialogVisible: false,
      form: {
        id: '',
        name: '',
        detail: '',
        story: '',
        img: '',
        logo: '',
        px: '',
        sh: '1',
        tuij: '0'
      },
      formRules: {
        name: [{ required: true, message: '请输入品牌名称', trigger: 'blur' }],
        px: [{ required: true, message: '请输入排序', trigger: 'blur' }],
        sh: [{ required: true, message: '请选择显示状态', trigger: 'change' }],
        tuij: [{ required: true, message: '请选择推荐状态', trigger: 'change' }]
      },
      multipleSelection: [],
      tableData: [],
      pageInfo: {
        total: 0,
        per_page: 10,
        current_page: 1,
        last_page: 1
      }
    }
  },
  created() {
    this.getList()
  },
  methods: {
         // 图片上传（field: 'img' | 'logo'）
    async customUpload(options, field = 'logo') {
      const { file } = options
      const timestamp = GLOBAL_CONFIG.getTimestamp()
      const sign = GLOBAL_CONFIG.generateSign()

      const formData = new FormData()
      formData.append('file', file)
      formData.append('file_url', 'upload/cakenav')
      formData.append('api_channel_no', GLOBAL_CONFIG.API_CHANNEL_NO)
      formData.append('timestamp', timestamp)
      formData.append('sign', sign)

      try {
        const response = await axios({
          url: GLOBAL_CONFIG.BASE_URL + '/admin/v1/upload',
          method: 'post',
          data: formData,
          headers: {
            'Content-Type': 'multipart/form-data',
            'Authorization': 'Bearer ' + localStorage.getItem('token')
          }
        })

        const resData = response.data

        if (resData.status === 200 || resData.code === 200) {
          const imgUrl = resData.data?.url || resData.data || resData.data_url
          this.form[field] = imgUrl
          this.$message.success('上传成功')
        } else {
          this.$message.error(resData.msg || resData.message || '上传失败')
          this.form[field] = ''
        }
      } catch (error) {
        console.error('上传失败:', error)
        if (error.response && error.response.data) {
          const errData = error.response.data
          if (errData.status === 200 || errData.code === 200) {
            const imgUrl = errData.data?.url || errData.data || errData.data_url
            this.form[field] = imgUrl
            this.$message.success('上传成功')
            return
          }
        }
        this.$message.error('上传失败，请稍后重试')
        this.form[field] = ''
      }
    },

    // 图片上传前验证
    beforeUpload(file) {
      const isImage = file.type.startsWith('image/')
      const isLt2M = file.size / 1024 / 1024 < 2

      if (!isImage) {
        this.$message.error('只能上传图片文件!')
        return false
      }
      if (!isLt2M) {
        this.$message.error('图片大小不能超过 2MB!')
        return false
      }
      return true
    },

    // 获取列表数据
    async getList() {
      this.tableLoading = true
      try {
        const params = { ...this.searchForm }
        // tuij 未选择时不传，避免后端按空值过滤
        if (!params.tuij && params.tuij !== '0') {
          delete params.tuij
        }
        const res = await hpBrandList(params)
        if (res.code === 200) {
          this.tableData = res.data.data
          this.pageInfo = {
            total: res.data.total,
            per_page: res.data.per_page,
            current_page: res.data.current_page,
            last_page: res.data.last_page
          }
        } else {
          this.$message.error(res.msg || '获取列表失败')
        }
      } catch (error) {
        this.$message.error('获取列表失败')
      } finally {
        this.tableLoading = false
      }
    },

    // 搜索
    handleSearch() {
      this.searchForm.page = 1
      this.getList()
    },

    // 编辑
    async handleEdit(row) {
      this.dialogTitle = '修改品牌'
      try {
        const res = await getHpBrand({ id: row.id })
        if (res.code === 200) {
          this.form = {
            id: res.data.id,
            name: res.data.name,
            detail: res.data.detail || '',
            story: res.data.story || '',
            img: res.data.img || '',
            logo: res.data.logo || '',
            px: res.data.px,
            sh: String(res.data.sh),
            tuij: String(res.data.tuij)
          }
          this.dialogVisible = true
          this.$nextTick(() => {
            this.$refs.form && this.$refs.form.clearValidate()
          })
        } else {
          this.$message.error(res.msg || '获取详情失败')
        }
      } catch (error) {
        this.$message.error('获取详情失败')
      }
    },

    // 提交表单
    submitForm() {
      this.$refs.form.validate(async (valid) => {
        if (valid) {
          this.submitLoading = true
          try {
            const params = { ...this.form }
            const res = await editHpBrand(params)

            if (res.code === 200) {
              this.$message.success('修改成功')
              this.dialogVisible = false
              this.getList()
            } else {
              this.$message.error(res.msg || '操作失败')
            }
          } catch (error) {
            this.$message.error('操作失败')
          } finally {
            this.submitLoading = false
          }
        }
      })
    },

    // 删除
    handleDelete(row) {
      this.$confirm('确认删除该品牌吗？', '提示', {
        confirmButtonText: '确定',
        cancelButtonText: '取消',
        type: 'warning'
      }).then(async () => {
        try {
          const res = await delHpBrand({ ids: String(row.id) })
          if (res.code === 200) {
            this.$message.success('删除成功')
            this.getList()
          } else {
            this.$message.error(res.msg || '删除失败')
          }
        } catch (error) {
          this.$message.error('删除失败')
        }
      }).catch(() => { })
    },

    // 批量删除
    batchDelete() {
      if (this.multipleSelection.length === 0) {
        this.$message.warning('请选择要删除的项')
        return
      }
      const ids = this.multipleSelection.map(item => item.id).join(',')
      this.$confirm('确认批量删除选中的品牌吗？', '提示', {
        confirmButtonText: '确定',
        cancelButtonText: '取消',
        type: 'warning'
      }).then(async () => {
        try {
          const res = await delHpBrand({ ids })
          if (res.code === 200) {
            this.$message.success('批量删除成功')
            this.getList()
          } else {
            this.$message.error(res.msg || '批量删除失败')
          }
        } catch (error) {
          this.$message.error('批量删除失败')
        }
      }).catch(() => { })
    },

    // 排序修改
    async handleSortChange(row) {
      try {
        const res = await pxHpBrand({
          id: row.id,
          px: row.px
        })
        if (res.code === 200) {
          this.$message.success('排序修改成功')
          this.getList()
        } else {
          this.$message.error(res.msg || '排序修改失败')
        }
      } catch (error) {
        this.$message.error('排序修改失败')
        this.getList()
      }
    },

    // 状态切换（显示状态 sh / 推荐状态 tuij）
    async handleStatusChange(row, type) {
      const currentVal = row[type]
      const previousVal = currentVal === 1 ? 0 : 1
      const statusText = type === 'sh'
        ? (currentVal === 1 ? '显示' : '取消显示')
        : (currentVal === 1 ? '推荐' : '取消推荐')

      try {
        await this.$confirm(`确定${statusText}该品牌?`, '提示', {
          confirmButtonText: '确定',
          cancelButtonText: '取消',
          type: 'warning'
        })

        const res = await switchHpBrand({ id: String(row.id), type: type })

        if (res.code === 200) {
          if (res.data && typeof res.data[type] !== 'undefined') {
            row[type] = res.data[type]
          }
          this.$message.success('状态修改成功')
          this.getList()
        } else {
          row[type] = previousVal
          this.$message.error(res.msg || '状态修改失败')
        }
      } catch (error) {
        row[type] = previousVal
        if (error !== 'cancel' && error !== 'close') {
          this.$message.error('状态修改失败')
        }
      }
    },

    // 表格选择
    handleSelectionChange(val) {
      this.multipleSelection = val
    },

    // 分页
    handleSizeChange(val) {
      this.searchForm.limit = val
      this.searchForm.page = 1
      this.getList()
    },

    handleCurrentChange(val) {
      this.searchForm.page = val
      this.getList()
    },

    // 关闭弹窗
    handleClose() {
      this.dialogVisible = false
    }
  }
}
</script>

<style>
.serchForm .search-form .el-input__inner {
  height: 36px;
  line-height: 36px;
}

.serchForm .search-form .el-form-item__content .el-button {
  padding: 10px 20px;
}

.serchForm .el-card__body {
  text-align: left;
}

.serchForm .el-input__icon {
  line-height: 36px;
}

.serchForm .el-form-item__content {
  line-height: 36px;
}

.avatar-uploader .el-upload {
  border-radius: 6px;
  cursor: pointer;
  position: relative;
  overflow: hidden;
}

.avatar-uploader .el-upload:hover {
  border-color: #409EFF;
}

.avatar {
  width: 178px;
  height: 82px;
  display: block;
  object-fit: contain;
}
</style>

<style lang="scss" scoped>
.cakeCarouslist {
  font-size: 14px;
  :deep(.avatar-uploader .el-upload) {
    border: 1px dashed #d9d9d9;
    width: 178px;
    height: 78px;
    line-height: 78px;
    background-color: #ffffff;
  }
  .search-card {
    margin-bottom: 20px;

    .search-form {
      :deep(.el-form-item) {
        margin-bottom: 0;
      }
    }
  }

  .pagination {
    margin-top: 20px;
    text-align: right;
  }
}
</style>