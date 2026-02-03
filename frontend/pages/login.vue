<template>
  <v-app>
    <v-main class="space-bg">
      <v-container class="fill-height" fluid>
        <v-row align="center" justify="center">
          <v-col cols="12" sm="8" md="6" lg="4">

            <v-card class="space-card pa-6">

              <!-- Title -->
              <div class="text-center my-4">
                <h2 class="text-h4 font-weight-bold space-title">
                  🚀 Welcome
                </h2>
                <p class="text-subtitle-1 space-subtitle">
                  {{ isLogin ? 'Login to system' : 'Register new user' }}
                </p>
              </div>

              <!-- WINDOW -->
              <v-window
                v-model="step"
                class="space-window"
                :touch="false"
              >

                <!-- LOGIN -->
                <v-window-item :value="1">
                  <div class="window-anim slide-left">
                    <v-form @submit.prevent="handleLogin">

                      <v-text-field
                        v-model="loginData.email"
                        prepend-inner-icon="mdi-email"
                        label="Email"
                        variant="outlined"
                        class="mb-3"
                      />

                      <v-text-field
                        v-model="loginData.password"
                        prepend-inner-icon="mdi-lock"
                        label="Password"
                        variant="outlined"
                        :type="showPass ? 'text' : 'password'"
                        :append-inner-icon="showPass ? 'mdi-eye' : 'mdi-eye-off'"
                        @click:append-inner="showPass = !showPass"
                        class="mb-2"
                      />

                      <v-btn
                        block
                        size="large"
                        class="rounded-xl font-weight-bold mt-4 space-btn"
                        elevation="0"
                        type="submit"
                        :loading="loading"
                      >
                        🌟 Login
                      </v-btn>

                      <div class="text-center mt-6">
                        <span class="text-body-2 space-subtitle">
                          Don't have an account?
                        </span>
                        <a
                          href="#"
                          class="text-decoration-none space-link"
                          @click.prevent="step = 2"
                        >
                          Register
                        </a>
                      </div>

                    </v-form>
                  </div>
                </v-window-item>

                <!-- REGISTER -->
                <v-window-item :value="2">
                  <div class="window-anim slide-right">
                    <v-form @submit.prevent="handleRegister">

                      <v-text-field
                        v-model="regData.email"
                        prepend-inner-icon="mdi-email"
                        label="Email"
                        variant="outlined"
                        density="compact"
                        class="mb-2"
                      />

                      <v-text-field
                        v-model="regData.password"
                        prepend-inner-icon="mdi-lock"
                        label="Password"
                        variant="outlined"
                        density="compact"
                        type="password"
                        class="mb-2"
                      />

                      <v-text-field
                        v-model="regData.name_th"
                        prepend-inner-icon="mdi-account"
                        label="Name (TH)"
                        variant="outlined"
                        density="compact"
                        class="mb-2"
                      />

                      <v-select
                        v-model="regData.department_id"
                        :items="data_departments"
                        item-title="name_th"
                        item-value="id"
                        prepend-inner-icon="mdi-domain"
                        label="Department"
                        variant="outlined"
                        density="compact"
                        class="mb-2"
                        :loading="loadingData"
                      />

                      <v-select
                        v-model="regData.org_group_id"
                        :items="org_groups"
                        item-title="name_th"
                        item-value="id"
                        prepend-inner-icon="mdi-office-building"
                        label="Org Group"
                        variant="outlined"
                        density="compact"
                        class="mb-4"
                        :loading="loadingData"
                      />

                      <v-btn
                        block
                        size="large"
                        class="rounded-xl font-weight-bold space-btn"
                        elevation="0"
                        type="submit"
                        :loading="loading"
                      >
                        🪐 Create User
                      </v-btn>

                      <div class="text-center mt-6">
                        <span class="text-body-2 space-subtitle">
                          Back to login?
                        </span>
                        <a
                          href="#"
                          class="text-decoration-none space-link"
                          @click.prevent="step = 1"
                        >
                          Login
                        </a>
                      </div>

                    </v-form>
                  </div>
                </v-window-item>

              </v-window>
            </v-card>

            <!-- Snackbar -->
            <v-snackbar v-model="snackbar.show" :color="snackbar.color" location="top">
              {{ snackbar.text }}
              <template #actions>
                <v-btn variant="text" @click="snackbar.show = false">Close</v-btn>
              </template>
            </v-snackbar>

          </v-col>
        </v-row>
      </v-container>
    </v-main>
  </v-app>
</template>

<script setup>
import { ref, computed, reactive, onMounted } from 'vue'
import axios from 'axios'
import { useAuthStore } from '~/stores/auth'

definePageMeta({ layout: false })

const step = ref(1)
const showPass = ref(false)
const loading = ref(false)
const loadingData = ref(false)

const isLogin = computed(() => step.value === 1)
const authStore = useAuthStore()
const router = useRouter()

const data_departments = ref([])
const org_groups = ref([])

const loginData = reactive({
  email: '',
  password: ''
})

const regData = reactive({
  email: '',
  password: '',
  name_th: '',
  department_id: null,
  org_group_id: null
})

const snackbar = reactive({
  show: false,
  text: '',
  color: 'success'
})

const fetchDropdownData = async () => {
  loadingData.value = true
  try {
    const [deptRes, orgRes] = await Promise.all([
      axios.get('http://localhost:7000/api/users/departments_show_all'),
      axios.get('http://localhost:7000/api/users/org_groups_show_all')
    ])
    data_departments.value = deptRes.data.data_departments
    org_groups.value = orgRes.data.data_org_groups
  } catch {
    showSnackbar('ไม่สามารถดึงข้อมูลได้', 'error')
  } finally {
    loadingData.value = false
  }
}

onMounted(fetchDropdownData)

const handleLogin = async () => {
  loading.value = true
  try {
    const res = await axios.post('http://localhost:7000/api/auth/login', loginData)
    authStore.setAuth(res.data.token, res.data.user)

    const role = authStore.user?.role
    if (role === 'admin') await router.push('/')
    else if (role === 'evaluatee') await router.push('/EvidenceSubmission')
    else if (role === 'evaluator') await router.push('/evaluation_index')
    else await router.push('/')

    showSnackbar('Login Successful!', 'success')
  } catch {
    showSnackbar('Login Failed', 'error')
  } finally {
    loading.value = false
  }
}

const handleRegister = async () => {
  loading.value = true
  try {
    await axios.post('http://localhost:7000/api/users/create', regData)
    showSnackbar('User Created Successfully!', 'success')
    setTimeout(() => step.value = 1, 1500)
  } catch {
    showSnackbar('Registration Failed', 'error')
  } finally {
    loading.value = false
  }
}

const showSnackbar = (text, color) => {
  snackbar.text = text
  snackbar.color = color
  snackbar.show = true
}
</script>

<style scoped>
/* 🌌 Background */
.space-bg {
  background: radial-gradient(circle at top, #2b1055, #1b1f3b, #0b0f2a);
  min-height: 100vh;
  overflow: hidden;
}

/* ✨ Stars */
.space-bg::before {
  content: "";
  position: absolute;
  inset: 0;
  background-image:
    radial-gradient(1px 1px at 20% 30%, white, transparent),
    radial-gradient(1px 1px at 80% 40%, white, transparent),
    radial-gradient(1px 1px at 50% 80%, white, transparent);
  opacity: 0.6;
  animation: twinkle 6s infinite alternate;
}

@keyframes twinkle {
  from { opacity: 0.3; }
  to { opacity: 0.8; }
}

/* 🪐 Card */
.space-card {
  background: rgba(255,255,255,0.12);
  backdrop-filter: blur(18px);
  border-radius: 26px;
  border: 1px solid rgba(255,255,255,0.25);
  box-shadow: 0 0 40px rgba(168,85,247,0.35);
  animation: float 6s ease-in-out infinite;
}

@keyframes float {
  50% { transform: translateY(-6px); }
}

/* 🎞️ Window Animation */
.space-window {
  overflow: hidden;
}

.window-anim {
  animation-duration: 0.45s;
  animation-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
}

.slide-right {
  animation-name: slideRightFade;
}

.slide-left {
  animation-name: slideLeftFade;
}

@keyframes slideRightFade {
  from {
    opacity: 0;
    transform: translateX(40px) scale(0.97);
  }
  to {
    opacity: 1;
    transform: translateX(0) scale(1);
  }
}

@keyframes slideLeftFade {
  from {
    opacity: 0;
    transform: translateX(-40px) scale(0.97);
  }
  to {
    opacity: 1;
    transform: translateX(0) scale(1);
  }
}

/* 🌈 Text & Button */
.space-title {
  background: linear-gradient(90deg, #f0abfc, #7dd3fc);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.space-subtitle {
  color: #e0e7ff;
}

.space-link {
  color: #a5b4fc;
  font-weight: bold;
  transition: transform .2s ease, text-shadow .2s ease;
}

.space-link:active {
  transform: scale(0.95);
  text-shadow: 0 0 8px rgba(165,180,252,0.8);
}

.space-btn {
  background: linear-gradient(135deg, #a855f7, #38bdf8);
  color: white;
  box-shadow: 0 0 18px rgba(168,85,247,0.6);
}

.space-btn:hover {
  box-shadow: 0 0 28px rgba(56,189,248,0.9);
}

/* 🔮 Inputs */
:deep(.v-field) {
  background: rgba(255,255,255,0.15);
  border-radius: 14px;
}

:deep(input),
:deep(.v-label) {
  color: #e0e7ff !important;
}
</style>


/* 📱 Mobile Responsive (390 x 844) */
@media (max-width: 420px) {

  /* Container */
  .v-container {
    padding: 16px !important;
  }

  /* Card */
  .space-card {
    padding: 20px !important;
    border-radius: 20px;
    animation: none; /* มือถือไม่ต้องลอย จะนิ่งและลื่นกว่า */
  }

  /* Title */
  .space-title {
    font-size: 1.6rem !important;
  }

  .space-subtitle {
    font-size: 0.9rem;
    line-height: 1.4;
  }

  /* Inputs */
  :deep(.v-field) {
    border-radius: 12px;
  }

  :deep(input) {
    font-size: 0.9rem;
  }

  /* Button */
  .space-btn {
    font-size: 0.95rem;
    padding: 14px 0;
  }

  /* Window animation spacing */
  .space-window {
    margin-top: 8px;
  }

  /* Reduce margins */
  .mb-4 {
    margin-bottom: 12px !important;
  }

  .mb-3 {
    margin-bottom: 10px !important;
  }

  .mt-6 {
    margin-top: 16px !important;
  }
}
