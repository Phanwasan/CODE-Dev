<template>
  <v-container fluid class="space-bg h-screen pa-6">

    <!-- ===== HEADER ===== -->
    <v-card class="glass-card mb-4" rounded="xl">
      <div class="d-flex align-center pa-4 space-header header-wrap">
        <v-avatar color="white" class="mr-3" size="48">
          <v-icon color="deep-purple-darken-2" icon="mdi-rocket-launch" size="large" />
        </v-avatar>

        <div>
          <div class="text-h6 font-weight-bold text-white">
            ระบบจัดการหมวดหมู่วิชาชีพ
          </div>
          <div class="text-caption text-purple-lighten-4">
            Vocational Categories Management
          </div>
        </div>

        <v-spacer />

        <v-btn
          color="pink-lighten-2"
          variant="flat"
          prepend-icon="mdi-logout"
          size="small"
          class="text-capitalize glow-btn logout-btn"
          @click="logout"
        >
          ออกจากระบบ
        </v-btn>
      </div>
    </v-card>

    <!-- ===== TABLE ===== -->
    <v-card class="glass-card" rounded="xl">
      <v-data-table
        :headers="headers"
        :items="categories"
        :search="search"
        :loading="loading"
        hover
        class="space-table"
      >
        <!-- TOP TOOLBAR -->
        <template #top>
          <v-toolbar flat color="transparent" class="px-2 pt-2 toolbar-wrap">
            <v-text-field
              v-model="search"
              density="compact"
              variant="outlined"
              label="ค้นหาชื่อ หรือ รหัส..."
              prepend-inner-icon="mdi-magnify"
              hide-details
              single-line
              rounded="lg"
              bg-color="white"
              class="search-input"
            />

            <v-spacer />

            <v-btn
              color="deep-purple-lighten-1"
              variant="flat"
              prepend-icon="mdi-plus-circle"
              rounded="lg"
              height="40"
              class="text-capitalize glow-btn add-btn"
              @click="add"
            >
              เพิ่มหมวดหมู่ใหม่
            </v-btn>
          </v-toolbar>
        </template>

        <!-- CODE -->
        <template #item.code="{ value }">
          <v-chip class="space-chip" size="small" label>
            <v-icon start icon="mdi-orbit" size="x-small" />
            {{ value }}
          </v-chip>
        </template>

        <!-- NAME -->
        <template #item.name_th="{ value }">
          <span class="font-weight-medium text-white">
            {{ value }}
          </span>
        </template>

        <!-- ACTIONS -->
        <template #item.actions="{ item }">
          <div class="d-flex justify-end">
            <v-btn
              icon="mdi-pencil"
              variant="text"
              color="amber-lighten-2"
              @click="edit(item.id)"
            />
            <v-btn
              icon="mdi-delete"
              variant="text"
              color="red-lighten-2"
              @click="remove(item.id)"
            />
          </div>
        </template>

        <!-- NO DATA -->
        <template #no-data>
          <div class="pa-10 text-center text-white">
            <v-icon size="64" class="mb-2">mdi-star-outline</v-icon>
            <div class="text-h6">ไม่พบข้อมูล</div>
            <div class="text-caption mb-4">ลองโหลดข้อมูลใหม่อีกครั้ง</div>
            <v-btn
              color="deep-purple-lighten-1"
              variant="outlined"
              prepend-icon="mdi-refresh"
              rounded="lg"
              @click="fetchData"
            >
              โหลดข้อมูลใหม่
            </v-btn>
          </div>
        </template>
      </v-data-table>
    </v-card>

    <!-- ===== DIALOG ===== -->
    <v-dialog v-model="dialog" max-width="500px">
      <v-card class="glass-card" rounded="xl">
        <v-toolbar color="deep-purple-darken-1">
          <v-toolbar-title class="text-white">
            <v-icon
              :icon="isEditing ? 'mdi-pencil-ruler' : 'mdi-creation-outline'"
              start
            />
            {{ isEditing ? 'แก้ไขหมวดหมู่' : 'เพิ่มหมวดหมู่ใหม่' }}
          </v-toolbar-title>
          <v-btn icon="mdi-close" variant="text" color="white" @click="dialog = false" />
        </v-toolbar>

        <v-card-text class="pa-6">
          <v-text-field
            v-model="formModel.code"
            label="รหัสหมวดหมู่"
            variant="outlined"
            prepend-inner-icon="mdi-barcode"
            rounded="lg"
          />

          <v-text-field
            v-model="formModel.name_th"
            label="ชื่อหมวดหมู่ (ไทย)"
            variant="outlined"
            prepend-inner-icon="mdi-format-list-text"
            rounded="lg"
          />
        </v-card-text>

        <v-card-actions class="pa-4">
          <v-spacer />
          <v-btn variant="text" color="grey-lighten-2" @click="dialog = false">
            ยกเลิก
          </v-btn>
          <v-btn
            color="pink-lighten-2"
            variant="flat"
            prepend-icon="mdi-content-save"
            rounded="lg"
            class="glow-btn"
            @click="save"
          >
            {{ isEditing ? 'อัปเดต' : 'บันทึก' }}
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

  </v-container>
</template>

<script setup>
import { ref, shallowRef, toRef, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import axios from 'axios'

const router = useRouter()
const search = ref('')
const loading = ref(false)

function createNewRecord() {
  return { code: '', name_th: '' }
}

const formModel = ref(createNewRecord())
const dialog = shallowRef(false)
const isEditing = toRef(() => !!formModel.value.id)
const categories = ref([])

const headers = [
  { title: 'ID', key: 'id' },
  { title: 'CODE', key: 'code' },
  { title: 'ชื่อหมวดหมู่', key: 'name_th' },
  { title: 'วันที่สร้าง', key: 'created_at', align: 'end' },
  { title: 'จัดการ', key: 'actions', sortable: false, align: 'end' },
]

const fetchData = async () => {
  loading.value = true
  try {
    const { data } = await axios.get('http://localhost:7000/api/users/list_all')
    categories.value = data.list
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  if (!localStorage.getItem('token')) router.push('/login')
  fetchData()
})

function add() {
  formModel.value = createNewRecord()
  dialog.value = true
}

function edit(id) {
  const f = categories.value.find(i => i.id === id)
  if (f) {
    formModel.value = { ...f }
    dialog.value = true
  }
}

function logout() {
  localStorage.removeItem('token')
  router.push('/login')
}

async function remove(id) {
  if (!confirm('ยืนยันการลบข้อมูล?')) return
  await axios.delete(`http://localhost:7000/api/cat/catdelete/${id}`)
  fetchData()
}

async function save() {
  if (isEditing.value) {
    await axios.put('http://localhost:7000/api/cat/updateCatigory', formModel.value)
  } else {
    await axios.post('http://localhost:7000/api/cat/createCatigory', formModel.value)
  }
  dialog.value = false
  fetchData()
}
</script>

<style scoped>
/* ===== SPACE BACKGROUND ===== */
.space-bg {
  background: radial-gradient(circle at top, #b290e6ff, #776192ff 70%);
  position: relative;
  overflow: hidden;
}

/* ===== GLASS CARD ===== */
.glass-card {
  background: rgba(255, 255, 255, 0.08) !important;
  backdrop-filter: blur(14px);
  border: 1px solid rgba(255, 255, 255, 0.15);
  color: white;
}

/* ===== HEADER ===== */
.space-header {
  background: linear-gradient(135deg, #6a11cb, #2575fc);
  border-radius: 16px;
}

/* ===== TABLE ===== */
.space-table {
  background: transparent !important;
}

/* ===== CHIP ===== */
.space-chip {
  background: linear-gradient(135deg, #ff0008ff, #ff3700ff);
  color: #000;
  font-weight: bold;
}

/* ===== GLOW BUTTON ===== */
.glow-btn {
  box-shadow: 0 0 14px rgba(255, 182, 193, 0.9);
}

/* 📱 MOBILE RESPONSIVE (390 x 844) */
@media (max-width: 420px) {

  .pa-6 {
    padding: 16px !important;
  }

  .header-wrap {
    flex-wrap: wrap;
    gap: 12px;
  }

  .logout-btn {
    width: 100%;
  }

  .toolbar-wrap {
    flex-direction: column;
    align-items: stretch;
    gap: 12px;
  }

  .search-input {
    width: 100%;
  }

  .add-btn {
    width: 100%;
  }

  :deep(.v-data-table__td),
  :deep(.v-data-table__th) {
    font-size: 0.85rem;
  }

  :deep(.v-dialog) {
    margin: 12px;
  }
}
</style>
