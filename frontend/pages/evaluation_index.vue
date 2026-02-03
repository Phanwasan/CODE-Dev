<script setup>
import { useRouter } from 'vue-router'
import { useAuthStore } from '~/stores/auth'
import { useDisplay } from 'vuetify'

const router = useRouter()
const config = useRuntimeConfig()
const authStore = useAuthStore()
const { mobile } = useDisplay()

const { data: assignments, pending, error } = await useFetch(
  `${config.public.apiBase}/api/evaluator/assignments`,
  {
    headers: { Authorization: `Bearer ${authStore.token}` }
  }
)

const items = computed(() => assignments.value || [])
const isMobile = computed(() => mobile.value)

const selectEvaluatee = (id) => {
  router.push(`/assess-hybrid?id=${id}`)
}

const getStatusColor = (status) => {
  if (status === 'completed') return 'green-lighten-2'
  if (status === 'in_progress') return 'amber-lighten-2'
  return 'grey-lighten-1'
}
</script>

<template>
  <v-container fluid class="space-bg pa-3 pa-md-6 min-h-screen">

    <!-- ===== HEADER ===== -->
    <v-card class="glass-card mb-5 pa-4" rounded="xl">
      <div class="d-flex align-center">
        <v-icon icon="mdi-orbit" size="32" class="me-3 text-purple-lighten-2" />
        <div>
          <div class="text-h5 font-weight-bold text-white">
            รายการประเมินบุคลากร
          </div>
          <div class="text-caption text-purple-lighten-3">
            Evaluation Assignments
          </div>
        </div>
      </div>
    </v-card>

    <!-- ===== LOADING ===== -->
    <div v-if="pending" class="text-center mt-16">
      <v-progress-circular indeterminate size="48" class="space-loader" />
      <div class="text-caption text-purple-lighten-3 mt-2">
        กำลังโหลดข้อมูลจากอวกาศ...
      </div>
    </div>

    <!-- ===== ERROR ===== -->
    <div v-else-if="error" class="text-center mt-16 text-red-lighten-2">
      🚨 {{ error.message }}
    </div>

    <!-- ===== EMPTY ===== -->
    <div v-else-if="items.length === 0" class="text-center mt-16 text-purple-lighten-3">
      🌙 ไม่มีรายการที่ต้องประเมิน
    </div>

    <!-- ================= DESKTOP GRID ================= -->
    <v-row v-else-if="!isMobile">
      <v-col
        v-for="item in items"
        :key="item.id"
        cols="12"
        sm="6"
        md="4"
      >
        <v-card
          class="glass-card h-100 hover-card"
          rounded="xl"
          @click="selectEvaluatee(item.id)"
        >
          <div class="pa-2 text-right">
            <v-chip
              :color="getStatusColor(item.status)"
              size="small"
              label
            >
              {{ item.status || 'pending' }}
            </v-chip>
          </div>

          <v-card-item class="text-center pt-2 pb-6">
            <v-avatar size="84" class="space-avatar mb-3">
              <span class="text-h4 font-weight-bold">
                {{ item.evaluatee_name?.charAt(0) }}
              </span>
            </v-avatar>

            <div class="text-h6 font-weight-bold text-white">
              {{ item.evaluatee_name }}
            </div>

            <div class="text-body-2 text-purple-lighten-3">
              {{ item.position }} | {{ item.department }}
            </div>

            <div class="text-caption text-indigo-lighten-3 mt-1">
              🪐 รอบ: {{ item.period_name }}
            </div>
          </v-card-item>
        </v-card>
      </v-col>
    </v-row>

    <!-- ================= MOBILE LIST ================= -->
    <div v-else>
      <v-card
        v-for="item in items"
        :key="item.id"
        class="glass-card mb-4"
        rounded="xl"
      >
        <v-card-text>
          <div class="d-flex align-center mb-3">
            <v-avatar size="56" class="space-avatar me-3">
              <span class="text-h6 font-weight-bold">
                {{ item.evaluatee_name?.charAt(0) }}
              </span>
            </v-avatar>

            <div class="flex-1">
              <div class="font-weight-bold text-white">
                {{ item.evaluatee_name }}
              </div>
              <div class="text-caption text-purple-lighten-3">
                {{ item.position }} | {{ item.department }}
              </div>
            </div>

            <v-chip
              :color="getStatusColor(item.status)"
              size="x-small"
            >
              {{ item.status || 'pending' }}
            </v-chip>
          </div>

          <div class="text-caption text-indigo-lighten-3 mb-3">
            🪐 รอบ: {{ item.period_name }}
          </div>

          <v-btn
            block
            color="deep-purple-lighten-2"
            variant="flat"
            rounded="pill"
            @click="selectEvaluatee(item.id)"
          >
            เริ่มประเมิน
          </v-btn>
        </v-card-text>
      </v-card>
    </div>

  </v-container>
</template>

<style scoped>
.space-bg {
  background: radial-gradient(circle at top, #2b1055, #090a1a 75%);
  position: relative;
}

.glass-card {
  background: rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.15);
  color: white;
}

.hover-card {
  transition: transform .25s ease, box-shadow .25s ease;
  cursor: pointer;
}
.hover-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 0 24px rgba(180,120,255,.35);
}

.space-avatar {
  background: linear-gradient(135deg, #a18cd1, #fbc2eb);
  color: #2b1055;
}

.space-loader {
  color: #b388ff;
}
</style>
