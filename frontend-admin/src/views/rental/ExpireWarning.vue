<template>
  <div class="expire-warning">
    <div class="page-header">
      <h2>合同到期预警</h2>
    </div>

    <div class="search-bar">
      <el-select
        v-model="selectedBuildingId"
        placeholder="按楼宇过滤"
        clearable
        style="width: 300px"
        @change="loadWarnings"
      >
        <el-option
          v-for="b in buildings"
          :key="b.id"
          :label="b.name"
          :value="b.id"
        />
      </el-select>
    </div>

    <div class="page-card">
      <el-table :data="warnings" v-loading="loading" stripe border>
        <el-table-column label="剩余天数" width="100" align="center">
          <template #default="{ row }">
            <el-tag :type="getDaysType(row.daysRemaining)" size="small">
              {{ row.daysRemaining }} 天
            </el-tag>
          </template>
        </el-table-column>
        <el-table-column prop="contractNumber" label="合同编号" width="150" />
        <el-table-column prop="tenantName" label="租赁方" width="120" />
        <el-table-column prop="tenantContact" label="联系电话" width="130" />
        <el-table-column prop="buildingName" label="所属楼宇" width="120" />
        <el-table-column prop="roomNumber" label="房间号" width="90" />
        <el-table-column label="月租金(元)" width="120" align="right">
          <template #default="{ row }">
            {{ Number(row.rentAmount).toLocaleString() }}
          </template>
        </el-table-column>
        <el-table-column prop="startDate" label="合同起始" width="110" />
        <el-table-column prop="endDate" label="合同到期" width="110" />
        <el-table-column
          prop="remark"
          label="备注"
          min-width="150"
          show-overflow-tooltip
        />
      </el-table>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { getExpireWarnings } from '@/api/rental'
import { getAllBuildings } from '@/api/building'

const loading = ref(false)
const warnings = ref([])
const buildings = ref([])
const selectedBuildingId = ref(null)

function getDaysType(days) {
  if (days <= 7) return 'danger'
  if (days <= 30) return 'warning'
  return 'success'
}

async function loadBuildings() {
  const res = await getAllBuildings()
  buildings.value = res.data
}

async function loadWarnings() {
  loading.value = true
  try {
    const params = { days: 60 }
    if (selectedBuildingId.value) {
      params.buildingId = selectedBuildingId.value
    }
    const res = await getExpireWarnings(params)
    warnings.value = res.data
  } finally {
    loading.value = false
  }
}

onMounted(async () => {
  await loadBuildings()
  loadWarnings()
})
</script>

<style scoped>
.expire-warning {
  padding: 20px;
}

.page-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.page-header h2 {
  margin: 0;
  font-size: 20px;
  font-weight: 500;
  color: #303133;
}

.search-bar {
  margin-bottom: 20px;
}

.page-card {
  background: #fff;
  border-radius: 4px;
  box-shadow: 0 2px 12px 0 rgba(0, 0, 0, 0.1);
  padding: 20px;
}
</style>
