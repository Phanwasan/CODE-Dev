<template>
  <v-container fluid class="space-bg pa-3 pa-md-6">

    <!-- ===== MAIN CARD ===== -->
    <v-card class="glass-card" rounded="xl">

      <!-- ===== TOOLBAR ===== -->
      <v-toolbar flat class="space-header rounded-t-xl">
        <v-toolbar-title class="font-weight-bold text-white">
          <v-icon icon="mdi-calendar-clock" start />
          จัดการรอบการประเมิน
        </v-toolbar-title>

        <v-spacer />

        <v-btn
          color="pink-lighten-2"
          prepend-icon="mdi-plus-circle"
          rounded="pill"
          class="glow-btn text-none"
          @click="openDialog()"
        >
          เปิดรอบใหม่
        </v-btn>
      </v-toolbar>

      <!-- ================= DESKTOP TABLE ================= -->
      <v-data-table
        v-if="!isMobile"
        :headers="headers"
        :items="periods"
        :loading="loading"
        hover
        class="space-table"
      >
        <template #item.period_date="{ item }">
          <div class="text-caption">
            <div>เริ่ม: {{ formatDate(item.start_date) }}</div>
            <div>สิ้นสุด: {{ formatDate(item.end_date) }}</div>
          </div>
        </template>

        <template #item.is_active="{ item }">
          <v-switch
            v-model="item.is_active"
            color="green-lighten-2"
            hide-details
            inset
            @update:model-value="toggleStatus(item)"
          />
        </template>

        <template #item.actions="{ item }">
          <v-btn
            icon="mdi-pencil"
            size="small"
            variant="text"
            color="amber-lighten-2"
            @click="openDialog(item)"
          />
          <v-btn
            icon="mdi-delete"
            size="small"
            variant="text"
            color="red-lighten-2"
            @click="deletePeriod(item.id)"
          />
        </template>
      </v-data-table>

      <!-- ================= MOBILE CARD VIEW ================= -->
      <div v-else class="pa-3">
        <v-card
          v-for="p in periods"
          :key="p.id"
          class="glass-card mb-4"
          rounded="xl"
        >
          <v-card-text>
            <div class="text-h6 font-weight-bold">
              {{ p.name_th }}
            </div>

            <div class="text-caption mt-1">
              รหัส: {{ p.code }} | ปี {{ p.buddhist_year }}
            </div>

            <div class="text-caption mt-2">
              {{ formatDate(p.start_date) }} – {{ formatDate(p.end_date) }}
            </div>

            <div class="d-flex align-center mt-3">
              <v-switch
                v-model="p.is_active"
                color="green-lighten-2"
                hide-details
                inset
                @update:model-value="toggleStatus(p)"
              />
              <span class="text-caption ms-2">
                {{ p.is_active ? 'เปิดใช้งาน' : 'ปิดใช้งาน' }}
              </span>
            </div>
          </v-card-text>

          <v-divider />

          <v-card-actions>
            <v-btn
              block
              color="amber-lighten-2"
              variant="flat"
              @click="openDialog(p)"
            >
              แก้ไข
            </v-btn>
            <v-btn
              block
              color="red-lighten-2"
              variant="tonal"
              @click="deletePeriod(p.id)"
            >
              ลบ
            </v-btn>
          </v-card-actions>
        </v-card>
      </div>

    </v-card>

    <!-- ================= DIALOG ================= -->
    <v-dialog
      v-model="dialog"
      :fullscreen="isMobile"
      max-width="600"
      persistent
    >
      <v-card class="glass-card" rounded="xl">

        <v-toolbar
          :color="isEditing ? 'amber-darken-1' : 'deep-purple-darken-1'"
          theme="dark"
        >
          <v-toolbar-title>
            {{ isEditing ? 'แก้ไขรอบการประเมิน' : 'สร้างรอบการประเมินใหม่' }}
          </v-toolbar-title>
          <v-btn icon="mdi-close" variant="text" @click="dialog = false" />
        </v-toolbar>

        <v-card-text class="pa-4 pa-md-6">
          <v-form ref="form" v-model="valid">
            <v-row dense>

              <v-col cols="12" md="6">
                <v-text-field
                  v-model="formModel.code"
                  label="รหัสรอบ"
                  variant="outlined"
                />
              </v-col>

              <v-col cols="12" md="6">
                <v-text-field
                  v-model="formModel.buddhist_year"
                  label="ปี พ.ศ."
                  type="number"
                  variant="outlined"
                />
              </v-col>

              <v-col cols="12">
                <v-text-field
                  v-model="formModel.name_th"
                  label="ชื่อรอบการประเมิน"
                  variant="outlined"
                />
              </v-col>

              <v-col cols="12" md="6">
                <v-text-field
                  v-model="formModel.start_date"
                  type="date"
                  label="วันที่เริ่ม"
                  variant="outlined"
                />
              </v-col>

              <v-col cols="12" md="6">
                <v-text-field
                  v-model="formModel.end_date"
                  type="date"
                  label="วันที่สิ้นสุด"
                  variant="outlined"
                />
              </v-col>

              <v-col cols="12">
                <v-checkbox
                  v-model="formModel.is_active"
                  label="เปิดใช้งานทันที"
                />
              </v-col>

            </v-row>
          </v-form>
        </v-card-text>

        <v-card-actions class="pa-4">
          <v-spacer />
          <v-btn variant="text" @click="dialog = false">ยกเลิก</v-btn>
          <v-btn
            color="pink-lighten-2"
            variant="flat"
            rounded="pill"
            class="glow-btn"
            @click="savePeriod"
          >
            บันทึก
          </v-btn>
        </v-card-actions>

      </v-card>
    </v-dialog>

  </v-container>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { useDisplay } from 'vuetify'
import axios from 'axios'

const { mobile } = useDisplay()
const isMobile = computed(() => mobile.value)

const periods = ref([])
const loading = ref(false)
const dialog = ref(false)
const valid = ref(false)

const formModel = ref({
  id: null,
  code: '',
  name_th: '',
  buddhist_year: new Date().getFullYear() + 543,
  start_date: '',
  end_date: '',
  is_active: false
})

const headers = [
  { title: 'รหัส', key: 'code' },
  { title: 'ปี', key: 'buddhist_year' },
  { title: 'ชื่อรอบ', key: 'name_th' },
  { title: 'ระยะเวลา', key: 'period_date' },
  { title: 'สถานะ', key: 'is_active' },
  { title: 'จัดการ', key: 'actions' }
]

const isEditing = computed(() => !!formModel.value.id)

const auth = () => ({
  headers: { Authorization: `Bearer ${localStorage.getItem('token')}` }
})

const fetchPeriods = async () => {
  loading.value = true
  const res = await axios.get('http://localhost:7000/api/admin/periods', auth())
  periods.value = res.data
  loading.value = false
}

const savePeriod = async () => {
  const payload = { ...formModel.value, is_active: formModel.value.is_active ? 1 : 0 }
  if (isEditing.value) {
    await axios.put(`http://localhost:7000/api/admin/periods/${payload.id}`, payload, auth())
  } else {
    await axios.post('http://localhost:7000/api/admin/periods', payload, auth())
  }
  dialog.value = false
  fetchPeriods()
}

const deletePeriod = async (id) => {
  if (!confirm('ยืนยันการลบ?')) return
  await axios.delete(`http://localhost:7000/api/admin/periods/${id}`, auth())
  fetchPeriods()
}

const toggleStatus = async (item) => {
  await axios.put(
    `http://localhost:7000/api/admin/periods/${item.id}/status`,
    { is_active: item.is_active },
    auth()
  )
}

const openDialog = (item = null) => {
  formModel.value = item
    ? { ...item, is_active: item.is_active === 1 }
    : { id: null, code: '', name_th: '', buddhist_year: new Date().getFullYear() + 543, start_date: '', end_date: '', is_active: false }
  dialog.value = true
}

const formatDate = d =>
  new Date(d).toLocaleDateString('th-TH', { dateStyle: 'medium' })

onMounted(fetchPeriods)
definePageMeta({ middleware: 'auth' })
</script>

<style scoped>
.space-bg {
  min-height: 100vh;
  background: radial-gradient(circle at top, #2b1055, #090a1a 70%);
}
.glass-card {
  background: rgba(255,255,255,.08);
  backdrop-filter: blur(14px);
  color: white;
}
.space-header {
  background: linear-gradient(135deg, #6a11cb, #2575fc);
}
.glow-btn {
  box-shadow: 0 0 14px rgba(255,182,193,.8);
}
</style>
