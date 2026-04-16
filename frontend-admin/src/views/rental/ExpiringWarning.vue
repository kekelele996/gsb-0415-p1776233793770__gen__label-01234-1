<template>
  <div class="page-container">
    <div class="page-header">
      <h1 class="page-title">租约到期预警</h1>
      <div class="page-subtitle">显示60天内即将到期的租赁合同，按到期时间升序排列</div>
    </div>

    <div class="filter-bar">
      <el-select
        v-model="filters.buildingId"
        placeholder="按楼宇筛选"
        clearable
        class="filter-item"
        style="width: 200px"
        @change="loadData"
      >
        <el-option
          v-for="building in buildingList"
          :key="building.id"
          :label="building.name"
          :value="building.id"
        />
      </el-select>
    </div>

    <div class="card">
      <el-table :data="tableData" v-loading="loading" stripe style="width: 100%">
        <el-table-column prop="buildingName" label="所属楼宇" min-width="120" />
        <el-table-column prop="roomNumber" label="房间号" min-width="100" />
        <el-table-column prop="tenantName" label="租客姓名" min-width="120" />
        <el-table-column prop="tenantContact" label="联系电话" min-width="130" />
        <el-table-column prop="rentAmount" label="月租金(元)" min-width="110" align="right">
          <template #default="scope">
            {{ scope.row.rentAmount ? Number(scope.row.rentAmount).toFixed(2) : '-' }}
          </template>
        </el-table-column>
        <el-table-column prop="contractNumber" label="合同编号" min-width="150" />
        <el-table-column prop="startDate" label="合同开始日期" min-width="130" />
        <el-table-column prop="endDate" label="合同终止日期" min-width="130" />
        <el-table-column label="剩余天数" min-width="100" align="center">
          <template # #default="scope">
            <el-tag :type="getDaysTagType(scope.row.daysRemaining)">
              {{ scope.row.daysRemaining }} 天
            </el-tag>
          </template>
        </el-table-column>
        <el-table-column prop="status" label="状态" min-width="100">
          <template # #default="scope">
            <el-tag type="success" v-if="scope.row.status === '有效'">有效</el-tag>
            <el-tag type="warning" v-else-if="scope.row.status === '到期'">到期</el-tag>
            <el-tag type="danger" v-else>终止</el-tag>
          </template>
        </el-table-column>
      </el-table>

      <div class="pagination-container">
        <el-pagination
          v-model:current-page="pagination.current"
          v-model:page-size="pagination.size"
          :page-sizes="[10, 20, 50, 100]"
          :total="pagination.total"
          layout="total, sizes, prev, pager, next, jumper"
          @size-change="loadData"
          @current-change="loadData"
        />
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue'
import { ElMessage } from 'element-plus'
import { getExpiringRentals } from '@/api/rental'
import { getBuildingList } from '@/api/building'
import dayjs from 'dayjs'

const loading = ref(false)
const tableData = ref([])
const buildingList = ref([])
const filters = ref({
  buildingId: null
})
const pagination = ref({
  current: 1,
  size: 10,
  total: 0
})

const loadBuildingList = async () => {
  try {
    const res = await getBuildingList({ current: 1, size: 1000 })
    buildingList.value = res.data.records
  } catch (e) {
    ElMessage.error('加载楼宇列表失败')
  }
}

const loadData = async () => {
  loading.value = true
  try {
    const params = {
      current: pagination.value.current,
      size: pagination.value.size,
      buildingId: filters.value.buildingId
    }
    const res = await getExpiringRentals(params)
    const records = res.data.records.map(item => {
      // 按自然日期计算天数差，忽略时间部分
      const endDate = dayjs(item.endDate).startOf('day')
      const today = dayjs().startOf('day')
      const daysRemaining = endDate.diff(today, 'day')
      return {
        ...item,
        daysRemaining: daysRemaining >= 0 ? daysRemaining : 0
      }
    })
    tableData.value = records
    pagination.value.total = res.data.total
  } catch (e) {
    ElMessage.error('加载数据失败')
  } finally {
    loading.value = false
  }
}

const getDaysTagType = (days) => {
  if (days <= 7) return 'danger'
  if (days <= 30) return 'warning'
  return 'info'
}

onMounted(() => {
  loadBuildingList()
  loadData()
})
</script>

<style scoped>
.filter-bar {
  display: flex;
  gap: 16px;
  margin-bottom: 16px;
}

.pagination-container {
  display: flex;
  justify-content: flex-end;
  margin-top: 16px;
}
</style>
