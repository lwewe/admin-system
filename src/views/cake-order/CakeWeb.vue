<template>
  <div class="list-container">
    <template v-if="IswebOrderList">
      <!-- 搜索栏 -->
      <el-card class="search-card serchForm">
        <el-form :inline="true" :model="searchForm" class="search-form">
          <el-form-item label="">
            <el-select v-model="searchForm.search_key" class="w150" placeholder="搜索字段">
              <el-option label="订单号" value="order_no"></el-option>
              <el-option label="第三方订单号" value="third_order_no"></el-option>
              <el-option label="品牌方订单号" value="order_code"></el-option>
              <el-option label="店铺名称" value="shopName"></el-option>
              <el-option label="品牌名称" value="brandName"></el-option>
              <el-option label="用户ID" value="uid"></el-option>
              <el-option label="福利卡ID" value="flkid"></el-option>
              <el-option label="福利卡号ID" value="flkhid"></el-option>
              <el-option label="用户手机号" value="uphone"></el-option>
              <el-option label="编号" value="id"></el-option>
            </el-select>
          </el-form-item>
          <el-form-item label="">
            <el-input v-model="searchForm.search_val" placeholder="搜索关键词" class="w180" clearable
              @keyup.enter.native="handleSearch()"></el-input>
          </el-form-item>

          <el-form-item label="">
            <el-select v-model="searchForm.px_key" class="w150" placeholder="排序字段">
              <el-option label="按下单时间" value="add_time"></el-option>
              <el-option label="按编号" value="id"></el-option>
            </el-select>
          </el-form-item>
          <el-form-item label="">
            <el-select v-model="searchForm.px_val" class="w120" placeholder="排序方式">
              <el-option label="降序" value="desc"></el-option>
              <el-option label="升序" value="asc"></el-option>
            </el-select>
          </el-form-item>
          <el-form-item label="">
            <el-date-picker v-model="searchForm.ks_time" type="date" placeholder="开始时间" class="w180"
              value-format="yyyy-MM-dd" format="yyyy-MM-dd">
            </el-date-picker>
          </el-form-item>
          <el-form-item label="">
            <el-date-picker v-model="searchForm.end_time" type="date" placeholder="结束时间" class="w180"
              value-format="yyyy-MM-dd" format="yyyy-MM-dd">
            </el-date-picker>
          </el-form-item>
          <el-form-item>
            <el-button type="primary" @click="handleSearch()">查询</el-button>

          </el-form-item>
          <el-form-item>
            <el-button type="success" @click="handleExport" :loading="exportLoading">导出</el-button>
          </el-form-item>
        </el-form>
      </el-card>

      <!-- 表格 -->
      <el-card class="search-card">
        <el-table ref="multipleTable" :data="tableData" border tooltip-effect="dark" style="width: 100%"
          v-loading="loading" stripe
          :header-cell-style="{ background: '#f5f7fa', color: '#606266', fontWeight: 'bold' }">
          <el-table-column label="订单ID" min-width="90" align="center">
            <template slot-scope="scope">
              {{ scope.row.id }}
            </template>
          </el-table-column>
<el-table-column label="品牌" align="center" width="80">
            <template slot-scope="scope">
              <div class="dflex al-center" style="justify-content: center;">
                <img v-if="scope.row.brandInfo && scope.row.brandInfo.logoThumbUrl"
                  :src="scope.row.brandInfo.logoThumbUrl" alt=""
                  style="width: 40px; height: 40px; object-fit: contain; border-radius: 4px;"
                  @error="handleImageError($event)" />
               
              </div>
            </template>
          </el-table-column>
          <el-table-column label="订单号" align="center" min-width="200">
            <template slot-scope="scope">
              订单号 <br>
              <span>{{ scope.row.order_no }}</span>

              <div>品牌方订单号 <br><span>{{ scope.row.order_code }}</span></div>
            </template>
          </el-table-column>

          <el-table-column label="第三方订单号" align="center" min-width="220">
            <template slot-scope="scope">
              <span>{{ scope.row.third_order_no }}</span>
            </template>
          </el-table-column>

          <!-- <el-table-column label="品牌方订单号" align="center" min-width="170">
            <template slot-scope="scope">
              <span>{{ scope.row.order_code }}</span>
            </template>
          </el-table-column> -->

          <el-table-column label="品牌 / 店铺" align="left" min-width="200">
            <template slot-scope="scope">
              
                 
                <div class="txtleft ml10">
                  <div class="product-name">{{ scope.row.brandName }}</div>
                  <span class="blueCl">{{ scope.row.shopName }}</span>
                </div>
               
            </template>
          </el-table-column>

          <el-table-column label="下单用户" align="center" min-width="100">
            <template slot-scope="scope">
              <a href="javascript:;" @click="viewUser(scope.row.uid)" class="user-link">
                {{ scope.row.uid }}
              </a>
            </template>
          </el-table-column>

          <el-table-column label="金额" align="center" min-width="110">
            <template slot-scope="scope">
              <div class="price-text">
               <span class="fs10">￥</span>{{ scope.row.total_fee }}
              </div>
              <div class="fs10" style="color:#909399;">协议价 <span style="font-size: 10px;">￥</span>{{ scope.row.price }}
              </div>
            </template>
          </el-table-column>

          <el-table-column label="支付状态" align="center" min-width="100">
            <template slot-scope="scope">
              <span :style="{ color: getPayStatusColor(scope.row.status) }">
                {{ getPayStatusText(scope.row.status) }}
              </span>
            </template>
          </el-table-column>

          <el-table-column label="订单状态" align="center" min-width="110">
            <template slot-scope="scope">
              <span :style="{ color: getOrderStatusColor(scope.row.orderstatus) }">
                {{ getOrderStatusText(scope.row.orderstatus) }}
              </span>
            </template>
          </el-table-column>

          <el-table-column label="退款金额" align="center" min-width="100">
            <template slot-scope="scope">
              <span :style="{ color: scope.row.refundAmount > 0 ? '#F56C6C' : '#909399' }">
                <span style="font-size: 10px;">￥</span>{{ scope.row.refundAmount || 0 }}
              </span>
            </template>
          </el-table-column>

          <el-table-column label="下单时间" align="center" min-width="160">
            <template slot-scope="scope">
              {{ formatTime(scope.row.add_time) }}
            </template>
          </el-table-column>

          <el-table-column label="操作" align="center" min-width="150" fixed="right">
            <template slot-scope="scope">
              <el-button type="primary" size="mini" @click="viewDetail(scope.row)">查看</el-button>
              <el-button type="danger" size="mini" @click="handleDelete(scope.row)">删除</el-button>





            </template>
          </el-table-column>
        </el-table>

        <!-- 加载更多按钮 -->
        <div class="loading-more" v-if="hasMore && tableData.length > 0">
          <el-button type="success" @click="loadMore" :loading="loadingMore" size="small">
            查看更多
          </el-button>
        </div>
      </el-card>

      <!-- 订单详情弹窗 -->
      <el-dialog title="烘培订单详情" :visible.sync="detailDialogVisible" width="70%" :before-close="closeDetailDialog">
        <div v-loading="detailLoading" style="width: 90%; margin: auto; text-align: left;">
          <template v-if="orderDetail">
            <el-form label-width="130px" label-position="right">
              <el-form-item label="订单ID：">
                <el-input v-model="orderDetail.id" readonly></el-input>
              </el-form-item>
              <el-form-item label="订单号：">
                <el-input v-model="orderDetail.order_no" readonly></el-input>
              </el-form-item>
              <el-form-item label="第三方订单号：">
                <el-input v-model="orderDetail.third_order_no" readonly></el-input>
              </el-form-item>
              <el-form-item label="品牌方订单号：">
                <el-input v-model="orderDetail.order_code" readonly></el-input>
              </el-form-item>
              <el-form-item label="下单用户ID：">
                <el-input v-model="orderDetail.uid" readonly></el-input>
              </el-form-item>
              <el-form-item label="品牌：">
                <el-input v-model="orderDetail.brandName" readonly></el-input>
              </el-form-item>
              <el-form-item label="店铺：">
                <el-input v-model="orderDetail.shopName" readonly></el-input>
              </el-form-item>
              <el-form-item label="店铺地址：">
                <el-input :value="orderDetail.shopInfo && orderDetail.shopInfo.address" readonly></el-input>
              </el-form-item>
              <el-form-item label="商品原价：">
                <el-input :value="'￥' + orderDetail.price" readonly></el-input>
              </el-form-item>
              <el-form-item label="实际扣款金额：">
                <el-input :value="'￥' + orderDetail.total_fee" readonly></el-input>
              </el-form-item>
              <el-form-item label="支付状态：">
                <el-tag :type="orderDetail.status == 1 ? 'success' : 'warning'" size="small">
                  {{ getPayStatusText(orderDetail.status) }}
                </el-tag>
              </el-form-item>
              <el-form-item label="订单状态：">
                <el-tag :type="getOrderStatusType(orderDetail.orderstatus)" size="small">
                  {{ getOrderStatusText(orderDetail.orderstatus) }}
                </el-tag>
              </el-form-item>
              <el-form-item label="退款金额：">
                <el-input :value="'￥' + (orderDetail.refundAmount || 0)" readonly></el-input>
              </el-form-item>
              <el-form-item label="下单时间：">
                <el-input :value="formatTime(orderDetail.add_time)" readonly></el-input>
              </el-form-item>
              <el-form-item label="福利卡信息：">
                <div v-if="orderDetail.fuli_list && orderDetail.fuli_list.length" style="width: 100%;">
                  <el-table :data="orderDetail.fuli_list" border size="mini" style="width: 100%;">
                    <el-table-column prop="id" label="福利卡ID" align="center"></el-table-column>
                    <el-table-column prop="num" label="卡号" align="center"></el-table-column>
                    <el-table-column prop="pass" label="密码" align="center"></el-table-column>
                    <el-table-column prop="price" label="面值" align="center"></el-table-column>
                    <el-table-column prop="kc" label="扣款金额" align="center"></el-table-column>
                  </el-table>
                </div>
                <span v-else style="color:#909399;">无</span>
              </el-form-item>
            </el-form>
          </template>
        </div>
      </el-dialog>

      <!-- 用户详情弹窗 -->
      <el-dialog title="用户详情" :visible.sync="userDialogVisible" width="50%" :before-close="closeUserDialog">
        <div v-loading="userLoading" style="width: 80%; margin: auto; text-align: left;">
          <template v-if="userDetail">
            <el-form label-width="130px" label-position="right">
              <el-form-item label="用户ID：">
                <el-input v-model="userDetail.id" readonly></el-input>
              </el-form-item>
              <el-form-item label="手机号：">
                <el-input v-model="userDetail.phone" readonly></el-input>
              </el-form-item>
              <el-form-item label="微信：">
                <el-input :value="userDetail.openid || '未绑定'" readonly></el-input>
              </el-form-item>
              <el-form-item label="头像：" style="text-align: left;">
                <img v-if="userDetail.img" :src="userDetail.img"
                  style="width: 80px; height: 80px; border-radius: 50%; object-fit: contain;" />
                <span v-else style="color: #909399;">暂无头像</span>
              </el-form-item>
              <el-form-item label="用户状态：">
                <el-tag :type="userDetail.sh == 0 ? 'success' : 'danger'" size="small">
                  {{ userDetail.sh == 0 ? '正常' : '禁用' }}
                </el-tag>
              </el-form-item>
              <el-form-item label="注册时间：">
                <el-input :value="formatTime(userDetail.add_time)" readonly></el-input>
              </el-form-item>
              <el-form-item label="最后登录：">
                <el-input :value="formatTime(userDetail.login_time)" readonly></el-input>
              </el-form-item>
              <el-form-item label="登录次数：">
                <el-input :value="userDetail.num || 0" readonly></el-input>
              </el-form-item>
              <el-form-item label="蛋叔ID：">
                <template v-if="userDetail.api_id === 0">
                  <el-tag type="warning" size="small">未关联</el-tag>
                </template>
                <el-input v-else :value="userDetail.api_id" readonly></el-input>
              </el-form-item>
            </el-form>
          </template>
        </div>
      </el-dialog>

      <!-- 分页 -->
      <div class="pagination">
        <el-pagination background layout="total, prev, pager, next, jumper" :total="total" :page-size="pageSize"
          :current-page="currentPage" @current-change="handlePageChange">
        </el-pagination>
        <div class="page-info">共 {{ total }} 条记录 {{ currentPage }}/{{ Math.ceil(total / pageSize) || 0 }} 页</div>
      </div>
    </template>
    <router-view></router-view>
  </div>
</template>

<script>
import { hqOrderList, getHqOrder, delHqOrder, hqExportOrder } from '@/api/modules/dgorder'
import * as XLSX from 'xlsx'

export default {
  name: 'BakingOrderList',
  data() {
    return {
      // 用户详情弹窗
      userDialogVisible: false,
      userDetail: null,
      userLoading: false,
      // 订单详情弹窗
      detailDialogVisible: false,
      orderDetail: null,
      detailLoading: false,
      // 导出loading
      exportLoading: false,

      searchForm: {
        search_key: 'order_no',
        search_val: '',
        ks_time: '',
        end_time: '',
        px_key: 'id',
        px_val: 'desc'
      },
      tableData: [],
      total: 0,
      pageSize: 20,
      currentPage: 1,
      loading: false,
      loadingMore: false,
      hasMore: false,
      multipleSelection: []
    }
  },
  mounted() {
    this.loadData()
  },
  methods: {
    // 构造查询参数
    buildParams(isExport = false) {
      const params = {
        search_key: this.searchForm.search_key || '',
        search_val: this.searchForm.search_val || '',
        px_key: 'id',
        px_val: 'desc',
        ks_time: this.searchForm.ks_time || '',
        end_time: this.searchForm.end_time || '',
        page: isExport ? 1 : this.currentPage,
        limit: isExport ? 1000 : this.pageSize
      }
      return params
    },

    // 加载数据
    async loadData(type = 'search') {
      if (type === 'search') {
        this.currentPage = 1
        this.loading = true
      } else {
        this.loadingMore = true
      }

      try {
        const params = this.buildParams(false)
        const res = await hqOrderList(params)

        if (res.code === 200) {
          const data = res.data
          const list = data.data || []
          if (type === 'loadMore') {
            this.tableData = [...this.tableData, ...list]
          } else {
            this.tableData = list
          }

          this.total = data.total || 0
          this.hasMore = this.tableData.length < this.total
        } else {
          this.$message.error(res.msg || '获取烘培订单列表失败')
        }
      } catch (error) {
        console.error('获取烘培订单列表失败:', error)
        this.$message.error('获取烘培订单列表失败')
      } finally {
        this.loading = false
        this.loadingMore = false
      }
    },

    // 搜索
    handleSearch() {
      this.loadData('search')
    },

    // 重置搜索
    resetSearch() {
      this.searchForm = {
        search_key: 'order_no',
        search_val: '',
        ks_time: '',
        end_time: '',
        px_key: 'id',
        px_val: 'desc'
      }
      this.handleSearch()
    },

    // 加载更多
    loadMore() {
      this.currentPage++
      this.loadData('loadMore')
    },

    // 分页切换
    handlePageChange(page) {
      this.currentPage = page
      this.loadData('search')
    },

    // 表格选择变化
    handleSelectionChange(val) {
      this.multipleSelection = val
    },

    // 支付状态
    getPayStatusText(status) {
      const map = { 0: '未支付', 1: '已支付' }
      return map[status] || '未知'
    },
    getPayStatusColor(status) {
      const map = { 0: '#E6A23C', 1: '#67C23A' }
      return map[status] || '#303133'
    },

    // 订单状态
    getOrderStatusText(orderstatus) {
      const map = {
        0: '待付款',
        2: '支付成功',
        4: '部分退款',
        5: '取消订单-全部退款'
      }
      return map[orderstatus] || '未知'
    },
    getOrderStatusColor(orderstatus) {
      const map = {
        0: '#E6A23C',
        2: '#67C23A',
        4: '#F56C6C',
        5: '#909399'
      }
      return map[orderstatus] || '#303133'
    },
    getOrderStatusType(orderstatus) {
      const map = {
        0: 'warning',
        2: 'success',
        4: 'danger',
        5: 'info'
      }
      return map[orderstatus] || 'info'
    },

    // 查看订单详情
    async viewDetail(row) {
      this.$router.push({
        name: 'CakeWebdetails',
        query: { id: row.id }
      })
    },
    closeDetailDialog() {
      this.detailDialogVisible = false
      this.orderDetail = null
    },

    // 删除订单
    handleDelete(row) {
      this.$confirm(`确定要删除订单「${row.order_no}」吗？`, '提示', {
        confirmButtonText: '确定',
        cancelButtonText: '取消',
        type: 'warning'
      })
        .then(async () => {
          try {
            const res = await delHqOrder({ ids: row.id })
            if (res.code === 200) {
              this.$message.success('删除成功')
              // 若当前页删除后为空且不是第一页，则回退一页
              if (this.tableData.length === 1 && this.currentPage > 1) {
                this.currentPage--
              }
              this.loadData('search')
            } else {
              this.$message.error(res.msg || '删除失败')
            }
          } catch (error) {
            console.error('删除失败:', error)
            this.$message.error('删除失败')
          }
        })
        .catch(() => { })
    },

    // 导出
    async handleExport() {
      this.exportLoading = true
      try {
        const params = this.buildParams(true)
        const res = await hqExportOrder(params)
        if (res.code === 200) {
          const { header, filename, data } = res.data || {}
          if (!data || !data.length) {
            this.$message.warning('没有可导出的数据')
            return
          }
          const sheetData = [header, ...data]
          const ws = XLSX.utils.aoa_to_sheet(sheetData)
          const wb = XLSX.utils.book_new()
          XLSX.utils.book_append_sheet(wb, ws, '烘培订单')
          XLSX.writeFile(wb, filename || '烘培订单.xlsx')
          this.$message.success('导出成功')
        } else {
          this.$message.error(res.msg || '导出失败')
        }
      } catch (error) {
        console.error('导出失败:', error)
        this.$message.error('导出失败')
      } finally {
        this.exportLoading = false
      }
    },

    // 查看用户
    async viewUser(uid) {
      this.userDialogVisible = true
      this.userDetail = null
      this.userLoading = true
      try {
        const { getRegister } = await import('@/api/modules/zhichong')
        const res = await getRegister({ id: uid })
        if (res.code === 200) {
          this.userDetail = res.data
        } else {
          this.$message.error('获取用户信息失败')
        }
      } catch (error) {
        this.$message.error('获取用户信息失败')
      } finally {
        this.userLoading = false
      }
    },
    closeUserDialog() {
      this.userDialogVisible = false
      this.userDetail = null
    },

    // 时间格式化（秒级时间戳）
    formatTime(timestamp) {
      if (!timestamp || timestamp == 0) return '-'
      const date = new Date(timestamp * 1000)
      const y = date.getFullYear()
      const m = String(date.getMonth() + 1).padStart(2, '0')
      const d = String(date.getDate()).padStart(2, '0')
      const h = String(date.getHours()).padStart(2, '0')
      const min = String(date.getMinutes()).padStart(2, '0')
      const s = String(date.getSeconds()).padStart(2, '0')
      return `${y}-${m}-${d} ${h}:${min}:${s}`
    },

    // 图片加载失败处理
    handleImageError(event) {
      event.target.src =
        'data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iODAiIGhlaWdodD0iODAiIHZpZXdCb3g9IjAgMCA4MCA4MCIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48cmVjdCB3aWR0aD0iODAiIGhlaWdodD0iODAiIGZpbGw9IiNGNUY3RkEiLz48dGV4dCB4PSI0MCIgeT0iNDAiIHRleHQtYW5jaG9yPSJtaWRkbGUiIGR5PSIuM2VtIiBmaWxsPSIjOTA5Mzk5IiBmb250LXNpemU9IjEyIj7mmoLml6Dlm77niYc8L3RleHQ+PC9zdmc+'
    }
  }, computed: {
    IswebOrderList() {
      return this.$route.name === 'cakeweb' || this.$route.path === '/cake-order/cakeweb'
    }
  },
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

.serchForm .el-form-item__label {
  line-height: 36px;
}

.serchForm .search-form .el-form-item {
  margin-top: 10px !important;
}

.serchForm .el-card__body {
  padding-top: 10px !important;
}
</style>

<style lang="scss" scoped>
.list-container {
  .pagination {
    background: #fff;
    padding: 15px 20px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-radius: 4px;
    margin-top: 20px;
    box-shadow: 0 1px 2px rgba(0, 0, 0, 0.05);
  }

  .page-info {
    font-size: 13px;
    color: #606266;
  }

  font-size: 14px;

  .search-card {
    margin-bottom: 20px;

    .search-form {
      :deep(.el-form-item) {
        margin-bottom: 0;
      }
    }
  }

  .dflex {
    display: flex;
  }

  .al-center {
    align-items: center;
  }

  .txtleft {
    text-align: left;
  }

  .ml10 {
    margin-left: 10px;
  }

  .product-name {
    font-size: 13px;
    color: #303133;
    margin-bottom: 5px;
  }

  .blueCl {
    color: #409eff;
    font-size: 12px;
  }

  .price-text {
    font-weight: 500;
  }

  .fs10 {
    font-size: 10px;
  }

  .user-link {
    color: #222222;
    text-decoration: none;
    cursor: pointer;
  }

  .img-placeholder {
    background: #f5f7fa;
    border-radius: 4px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 12px;
    color: #909399;
  }

  .loading-more {
    text-align: center;
    padding: 20px 0;
    background: #fff;
  }

  .table-card {
    .pagination {
      margin-top: 20px;
      text-align: right;
    }
  }

  .w120 {
    width: 120px;
  }

  .w150 {
    width: 150px;
  }

  .w180 {
    width: 180px;
  }
}
</style>