<template>
  <div class="lease-warning">
    <div class="page-header">
      <h2>租约到期预警</h2>
    </div>

    <div class="search-bar">
      <el-select
        v-model="query.buildingId"
        placeholder="选择楼宇"
        clearable
        style="width: 200px"
        @change="loadData"
      >
        <el-option
          v-for="b in buildings"
          :key="b.id"
          :label="b.name"
          :value="b.id"
        />
      </el-select>
      <el-button type="primary" @click="loadData">
        <el-icon><Search /></el-icon>查询
      </el-button>
      <el-button @click="handleReset">重置</el-button>
    </div>

    <div class="page-card">
      <el-table :data="tableData" v-loading="loading" stripe border>
        <el-table-column label="剩余天数" width="100" align="center">
          <template #default="{ row }">
            <el-tag :type="getDaysType(row.daysRemaining)" size="small">
              {{ row.daysRemaining }} 天
            </el-tag>
          </template>
        </el-table-column>
        <el-table-column prop="buildingName" label="楼宇" width="130" />
        <el-table-column prop="roomNumber" label="房间号" width="90" />
        <el-table-column prop="tenantName" label="租客姓名" width="100" />
        <el-table-column prop="tenantContact" label="联系电话" width="120" />
        <el-table-column label="月租金(元)" width="120" align="right">
          <template #default="{ row }">
            {{ Number(row.rentAmount).toLocaleString() }}
          </template>
        </el-table-column>
        <el-table-column prop="startDate" label="起租日期" width="110" />
        <el-table-column prop="endDate" label="到期日期" width="110" />
        <el-table-column prop="paymentCycle" label="支付周期" width="90" />
      </el-table>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted, computed } from 'vue'
import { ElMessage } from 'element-plus'
import { getExpiringRentals } from '@/api/rental'
import { getAllBuildings } from '@/api/building'

const loading = ref(false)
const tableData = ref([])
const buildings = ref([])

const query = reactive({
  days: 60,
  buildingId: null
})

function getDaysType(days) {
  if (days <= 7) return 'danger'
  if (days <= 30) return 'warning'
  return 'success'
}

function calculateDaysRemaining(endDate) {
  const today = new Date()
  const end = new Date(endDate)
  const diffTime = end - today
  const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24))
  return diffDays
}

async function loadData() {
  loading.value = true
  try {
    const res = await getExpiringRentals(query)
    tableData.value = res.data.map(item => ({
      ...item,
      daysRemaining: calculateDaysRemaining(item.endDate)
    }))
  } finally {
    loading.value = false
  }
}

function handleReset() {
  query.buildingId = null
  loadData()
}

onMounted(async () => {
  const res = await getAllBuildings()
  buildings.value = res.data
  loadData()
})
</script>
