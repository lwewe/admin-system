<template>
  <div class="order-detail">
    <el-card class="detail-card" v-loading="loading">

      <div v-if="order">
        <!-- 板块1：订单基本信息 -->
        <table class="detail-table">
          <tbody>
            <tr>
              <th colspan="2" style="text-align: left; background-color: #e8eaed;">
                订单号：{{ order.order_no }}
              </th>
              <th width="15%" style="background-color: #e8eaed; text-align: left;">
                下单用户：<span class="user-link" @click="viewUser(order.uid)">{{ order.uid }}</span>
              </th>
              <th width="10%" style="background-color: #e8eaed; text-align: left;">
                总价：<span class="price-text"><span class="fs10">￥</span>{{ order.total_fee }}</span>
              </th>
              <th width="18%" style="background-color: #e8eaed; text-align: left;">
                下单时间：{{ formatTime(order.add_time) }}
              </th>
            </tr>
            <tr>
              <td width="10%">ID：{{ order.id }}</td>
              <td width="25%" style="text-align: left;">第三方订单号：{{ order.third_order_no }}</td>
              <td width="20%" style="text-align: left;">品牌方订单号：{{ order.order_code }}</td>
              <td width="15%" style="text-align: left;">
                支付状态：
                <span :style="{ color: getPayStatusColor(order.status) }">
                  {{ getPayStatusText(order.status) }}
                </span>
              </td>
              <td width="15%" style="text-align: left;">
                订单状态：
                <span :style="{ color: getOrderStatusColor(order.orderstatus) }">
                  {{ getOrderStatusText(order.orderstatus) }}
                </span>
              </td>
            </tr>
            <tr>
              <td colspan="2" style="text-align: left;">
                品牌：{{ order.brandName || '-' }}
              </td>
              <td colspan="2" style="text-align: left;">
                店铺：{{ order.shopName || '-' }}
              </td>
              <td style="text-align: left;">
                退款金额：
                <span :style="{ color: order.refundAmount > 0 ? '#F56C6C' : '#909399' }">
                   {{ order.refundAmount || 0 }}
                </span>
              </td>
            </tr>
            <tr>
              <td colspan="5" style="text-align: left;">
                店铺地址：{{ (order.shopInfo && order.shopInfo.address) || '-' }}
              </td>
            </tr>
          </tbody>
        </table>

        <!-- 板块2：品牌信息 -->
        <table class="detail-table" v-if="order.brandInfo">
          <tbody>
            <tr>
              <td width="12%" style="text-align: center;">
                <img
                  v-if="order.brandInfo.logoThumbUrl"
                  :src="order.brandInfo.logoThumbUrl"
                  width="50"
                  style="border-radius: 4px;"
                  @error="handleImageError($event)"
                />
                <div v-else class="img-placeholder">暂无图片</div>
              </td>
              <td width="30%" style="text-align: left;">
                品牌名称：{{ order.brandInfo.brandName || '-' }}
              </td>
              <td width="30%" style="text-align: left;">
                品牌ID：{{ order.brandInfo.id || '-' }}
              </td>
              
            </tr>
          </tbody>
        </table>

        <!-- 板块3：福利卡支付信息 -->
        <el-card class="mt20">
          <div>支付信息</div>
          <div class="panel-body">
             
            <div v-if="order.fuli_list && order.fuli_list.length > 0">
              <div v-for="card in order.fuli_list" :key="card.id" style="line-height: 2;">
                <span class="gray-label">福利卡：</span>
                <span class="dangerCl">{{ getCardTypeNameByPid(card.pid) }}</span>
                {{ card.num }}
                <span style="display: inline-block; width: 160px; padding-left: 10px;">
                  余额：<span class="fs10">￥</span>{{ card.price }}
                </span>
                扣除 <span class="price-text"><span class="fs10">￥</span>{{ card.kc }}</span>


                 <el-button
          type="danger"
          size="mini"
          v-if="isadmin == 1"
          style="margin-left: 10px; margin-right: 10px;"
          @click="openFuliEdit(card)"
        >修改</el-button>
              </div>
            </div>
            <div v-if="!order.total_fee && (!order.fuli_list || order.fuli_list.length === 0)" style="color: #909399;">
              暂无支付信息
            </div>
          </div>
        </el-card>

        <!-- 底部操作 -->
        <div class="mt20" style="text-align: right;">
          <el-button size="small" @click="goBack">返回</el-button>
        </div>
      </div>

      <div v-if="!order && !loading" style="text-align: center; padding: 80px 0; color: #909399;">
        <i class="el-icon-document" style="font-size: 60px; color: #dcdfe6;"></i>
        <p style="margin-top: 10px;">暂无订单数据</p>
      </div>
    </el-card>
<fuli-edit-drawer
  :drawer-visible.sync="fuliDrawerVisible"
  :fuli-data="currentFuliData"
  @success="onFuliEditSuccess"
  @close="onFuliEditClose"
/>
    <!-- 用户详情弹窗 -->
    <el-dialog title="用户详情" :visible.sync="userDialogVisible" width="50%" :before-close="closeUserDialog">
      <div v-loading="userLoading" style="width: 80%; margin: auto; text-align: left;">
        <template v-if="userDetail">
          <el-form label-width="130px" label-position="right">
            <el-form-item label="用户ID："><el-input v-model="userDetail.id" readonly></el-input></el-form-item>
            <el-form-item label="手机号："><el-input v-model="userDetail.phone" readonly></el-input></el-form-item>
            <el-form-item label="微信："><el-input :value="userDetail.openid || '未绑定'" readonly></el-input></el-form-item>
            <el-form-item label="头像：" style="text-align: left;">
              <img v-if="userDetail.img" :src="userDetail.img" style="width:80px;height:80px;border-radius:50%;object-fit:contain;" />
              <span v-else style="color:#909399;">暂无头像</span>
            </el-form-item>
            <el-form-item label="用户状态：">
              <el-tag :type="userDetail.sh == 0 ? 'success' : 'danger'" size="small">
                {{ userDetail.sh == 0 ? '正常' : '禁用' }}
              </el-tag>
            </el-form-item>
            <el-form-item label="注册时间："><el-input :value="formatTime(userDetail.add_time)" readonly></el-input></el-form-item>
            <el-form-item label="最后登录："><el-input :value="formatTime(userDetail.login_time)" readonly></el-input></el-form-item>
            <el-form-item label="登录次数："><el-input :value="userDetail.num || 0" readonly></el-input></el-form-item>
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
  </div>
</template>

<script>
import { getHqOrder } from '@/api/modules/dgorder'
import FuliEditDrawer from '@/components/FuliEditDrawer.vue'  // ✅ 新增
export default {
  name: 'CakeWebdetails',components: { FuliEditDrawer },
  data() {
    return {   isadmin: localStorage.getItem('is_super_admin'),  // ✅ 新增
      fuliDrawerVisible: false,      // ✅ 新增
      currentFuliData: {},           // ✅ 新增
      loading: false,
      order: null,
      userDialogVisible: false,
      userDetail: null,
      userLoading: false,
      cardTypeMap: {
        1: '超级卡', 2: '蛋糕卡', 3: '电影卡', 4: '图书卡',
        5: '超级券', 6: '蛋糕券', 7: '电影券', 8: '图书券',
        9: '悦享卡', 10: '商城尊享券', 11: '电影尊享券',
        12: '蛋糕尊享券', 13: '提货券', 14: '工会消费券', 15: '超级A卡', 16: '蛋糕A卡'
      }
    }
  },
  mounted() {
    this.loadDetail()
  },
  methods: {
       // ✅ 新增三个方法
    openFuliEdit(fuli) {
      this.currentFuliData = { ...fuli }
      this.fuliDrawerVisible = true
    },

    onFuliEditSuccess(data) {
      console.log('福利卡修改成功:', data)
      this.loadDetail()   // 刷新详情
    },

    onFuliEditClose() {
      this.currentFuliData = {}
    },
    async loadDetail() {
      const id = this.$route.query.id
      if (!id) { this.$message.error('缺少订单ID'); return }
      this.loading = true
      try {
        const res = await getHqOrder({ id })
        if (res.code === 200) {
          this.order = res.data
        } else {
          this.$message.error(res.msg || '获取订单详情失败')
        }
      } catch (e) {
        console.error('获取订单详情失败:', e)
        this.$message.error('获取订单详情失败')
      } finally {
        this.loading = false
      }
    },

    getCardTypeNameByPid(pid) {
      return this.cardTypeMap[pid] || '福利卡'
    },

    getPayStatusText(status) {
      const map = { 0: '未支付', 1: '已支付' }
      return map[status] || '未知'
    },
    getPayStatusColor(status) {
      const map = { 0: '#E6A23C', 1: '#67C23A' }
      return map[status] || '#303133'
    },

    getOrderStatusText(orderstatus) {
      const map = { 0: '待付款', 2: '支付成功', 4: '部分退款', 5: '取消订单-全部退款' }
      return map[orderstatus] || '未知'
    },
    getOrderStatusColor(orderstatus) {
      const map = { 0: '#E6A23C', 2: '#67C23A', 4: '#F56C6C', 5: '#909399' }
      return map[orderstatus] || '#303133'
    },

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

    formatTime(ts) {
      if (!ts) return '-'
      const d = new Date(ts * 1000)
      const pad = n => String(n).padStart(2, '0')
      return `${d.getFullYear()}-${pad(d.getMonth() + 1)}-${pad(d.getDate())} ${pad(d.getHours())}:${pad(d.getMinutes())}:${pad(d.getSeconds())}`
    },

    goBack() { this.$router.go(-1) },
    handleImageError(e) { e.target.style.display = 'none' }
  }
}
</script>

<style scoped>
.order-detail {
  background: #f5f7fa;
}

.detail-card {
  text-align: left;
  padding-bottom: 20px;
}

/* 表格 */
.detail-table {
  width: 100%;
  border-collapse: collapse;
  margin-bottom: 16px;
  background: #fff;
  border-radius: 6px;
  overflow: hidden;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.05);
}

.detail-table th,
.detail-table td {
  padding: 8px 12px;
  border: 1px solid #EBEEF5;
  vertical-align: middle;
  font-size: 13px;
}

.detail-table th {
  font-weight: 500;
}

.price-text {
  color: #222222;
}

.gray-label {
  color: #666666;
  width: 70px;
  text-align: right;
  display: inline-block;
}

.dangerCl {
  color: #F56C6C;
  font-weight: 500;
}

.fs10 {
  font-size: 10px;
}

.user-link {
  color: #409eff;
  cursor: pointer;
}

.img-placeholder {
  width: 50px;
  height: 50px;
  background: #f5f7fa;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 12px;
  color: #909399;
  border-radius: 4px;
  margin: 0 auto;
}

.panel-body {
  padding: 14px 16px;
  font-size: 14px;
  line-height: 1.8;
}

.mt20 {
  margin-top: 20px;
}
</style>