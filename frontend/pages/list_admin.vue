<template>
  <div class="space-root">
    <!-- 🌟 STAR LAYERS -->
    <div class="stars"></div>
    <div class="stars2"></div>

    <v-card class="space-card pa-4" elevation="0">
      <v-data-table
        :headers="headers"
        :items="users"
        :loading="loading"
        item-key="id"
        hover
        density="comfortable"
        class="space-table"
      >
        <!-- ===== TOP ===== -->
        <template #top>
          <v-toolbar flat class="space-toolbar toolbar-wrap">
            <v-toolbar-title class="space-title">
              🚀 Admin User Control
            </v-toolbar-title>
            <v-spacer />
            <v-btn
              class="space-btn add-btn"
              prepend-icon="mdi-plus-circle"
              @click="add"
            >
              Add User
            </v-btn>
          </v-toolbar>
        </template>

        <!-- ===== STATUS ===== -->
        <template #item.status="{ value }">
          <v-chip class="status-chip" :class="value" size="small">
            {{ value }}
          </v-chip>
        </template>

        <!-- ===== DATE ===== -->
        <template #item.created_at="{ value }">
          🌙 {{ new Date(value).toLocaleDateString('th-TH') }}
        </template>

        <!-- ===== ACTION ===== -->
        <template #item.actions="{ item }">
          <v-btn
            icon="mdi-pencil"
            size="small"
            variant="text"
            color="purple-lighten-2"
            @click="edit(item.raw)"
          />
          <v-btn
            icon="mdi-delete"
            size="small"
            variant="text"
            color="pink-lighten-2"
            @click="remove(item.raw.id)"
          />
        </template>

        <!-- ===== EMPTY ===== -->
        <template #no-data>
          <div class="empty">
            🪐 ไม่มีข้อมูลในจักรวาลนี้
            <v-btn class="mt-3" variant="outlined" @click="fetchData">
              Reload
            </v-btn>
          </div>
        </template>
      </v-data-table>
    </v-card>

    <!-- 🌌 DIALOG -->
    <v-dialog v-model="dialog" max-width="520">
      <v-card class="space-dialog">
        <v-toolbar flat class="dialog-toolbar">
          <v-toolbar-title>
            {{ isEditing ? '🛠 Edit Astronaut' : '👩‍🚀 New Astronaut' }}
          </v-toolbar-title>
          <v-spacer />
          <v-btn icon="mdi-close" variant="text" @click="dialog = false" />
        </v-toolbar>

        <v-card-text class="pa-6">
          <v-text-field v-model="form.email" label="Email" variant="outlined" />
          <v-text-field v-model="form.name_th" label="ชื่อ" variant="outlined" />

          <v-row dense>
            <v-col cols="6">
              <v-select
                v-model="form.role"
                :items="['admin', 'evaluatee', 'evaluator']"
                label="Role"
              />
            </v-col>
            <v-col cols="6">
              <v-select
                v-model="form.status"
                :items="['active', 'disabled']"
                label="Status"
              />
            </v-col>
          </v-row>

          <v-text-field
            v-model="form.password"
            label="Password"
            :type="showPwd ? 'text' : 'password'"
            :append-inner-icon="showPwd ? 'mdi-eye-off' : 'mdi-eye'"
            @click:append-inner="showPwd = !showPwd"
          />
        </v-card-text>

        <v-card-actions class="pa-4">
          <v-spacer />
          <v-btn variant="text" @click="dialog = false">Cancel</v-btn>
          <v-btn class="space-btn save-btn" @click="save">
            {{ isEditing ? 'Update' : 'Save' }}
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
  </div>
</template>

<script setup>
/* 🔧 LOGIC เดิมทั้งหมด (ไม่แตะ) */
import { ref, computed, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import axios from 'axios'

const router = useRouter()
const users = ref([])
const loading = ref(false)
const dialog = ref(false)
const showPwd = ref(false)

const headers = [
  { title: 'ID', key: 'id' },
  { title: 'Email', key: 'email' },
  { title: 'ชื่อ', key: 'name_th' },
  { title: 'Role', key: 'role' },
  { title: 'Status', key: 'status' },
  { title: 'Created', key: 'created_at' },
  { title: 'Actions', key: 'actions', sortable: false },
]

const form = ref({
  id: null,
  email: '',
  name_th: '',
  password: '',
  role: 'evaluatee',
  status: 'active',
})

const isEditing = computed(() => !!form.value.id)

function checkAuth() {
  const u = JSON.parse(localStorage.getItem('user_info') || '{}')
  if (u.role !== 'admin') {
    router.push('/login')
    return false
  }
  return true
}

async function fetchData() {
  if (!checkAuth()) return
  const token = localStorage.getItem('token')
  const { data } = await axios.get('http://localhost:7000/api/admin/users', {
    headers: { Authorization: `Bearer ${token}` },
  })
  users.value = data
}

function add() {
  form.value = {
    id: null,
    email: '',
    name_th: '',
    password: '',
    role: 'evaluatee',
    status: 'active',
  }
  dialog.value = true
}

function edit(i) {
  form.value = { ...i, password: '' }
  dialog.value = true
}

async function remove(id) {
  const token = localStorage.getItem('token')
  await axios.delete(`http://localhost:7000/api/admin/users/${id}`, {
    headers: { Authorization: `Bearer ${token}` },
  })
  fetchData()
}

async function save() {
  const token = localStorage.getItem('token')
  const h = { headers: { Authorization: `Bearer ${token}` } }
  isEditing.value
    ? await axios.put(
        `http://localhost:7000/api/admin/users/${form.value.id}`,
        form.value,
        h
      )
    : await axios.post(
        'http://localhost:7000/api/admin/users',
        form.value,
        h
      )
  dialog.value = false
  fetchData()
}

onMounted(fetchData)
</script>

<style scoped>
/* 🌌 BACKGROUND */
.space-root {
  min-height: 100vh;
  padding: 24px;
  background: radial-gradient(circle at top, #b7c9ff, #6d5dfc, #2b1055);
  position: relative;
  overflow: hidden;
}

/* ⭐ STARS */
.stars,
.stars2 {
  position: absolute;
  inset: 0;
  background-image: radial-gradient(1px 1px at 20px 30px, #fff, transparent);
  animation: float 120s linear infinite;
}
.stars2 {
  animation-duration: 200s;
  opacity: 0.4;
}

@keyframes float {
  from {
    transform: translateY(0);
  }
  to {
    transform: translateY(-2000px);
  }
}

/* 🧊 GLASS CARD */
.space-card {
  backdrop-filter: blur(14px);
  background: rgba(255, 255, 255, 0.18);
  border-radius: 24px;
}

/* 🛸 TOOLBAR */
.space-toolbar {
  background: transparent;
}
.space-title {
  font-weight: 700;
  color: BlueSky;
}

/* 💜 BUTTON */
.space-btn {
  background: linear-gradient(135deg, #ffb7ff, #b7c9ff);
  color: #2b1055;
  border-radius: 999px;
  font-weight: 600;
}

/* STATUS */
.status-chip.active {
  background: #a7f3d0;
}
.status-chip.disabled {
  background: #e5e7eb;
}

/* 🪐 DIALOG */
.space-dialog {
  background: rgba(255, 255, 255, 0.9);
  border-radius: 28px;
}
.dialog-toolbar {
  background: linear-gradient(90deg, #c7b7ff, #ffb7ff);
  color: #2b1055;
}

/* EMPTY */
.empty {
  text-align: center;
  padding: 40px;
  color: white;
}

/* =========================
   📱 MOBILE FULL WIDTH FIX
========================= */
@media (max-width: 420px) {
  /* 🔑 ปลดล็อก Vuetify Layout */
  :deep(html),
  :deep(body),
  :deep(.v-application),
  :deep(.v-application__wrap),
  :deep(.v-main) {
    width: 100vw !important;
    max-width: 100vw !important;
    margin: 0 !important;
    padding: 0 !important;
    overflow-x: hidden;
  }

  /* ลบกรอบรอบจอ */
  .space-root {
    padding: 0 !important;
  }

  /* การ์ดเต็มจอ */
  .space-card {
    border-radius: 0 !important;
    min-height: 100vh;
    width: 100vw;
    box-shadow: none !important;
  }

  /* ตารางเต็ม */
  :deep(.v-data-table) {
    width: 100vw;
  }

  /* ปุ่ม Add เต็ม */
  .add-btn,
  .save-btn {
    width: 100%;
  }

  /* Dialog ไม่ล้น */
  :deep(.v-dialog) {
    margin: 0;
    max-width: 100vw !important;
  }
}
</style>
