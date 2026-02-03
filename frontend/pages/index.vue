<!-- pages/dashboard/index.vue -->
<script setup>
import { ref, onMounted } from 'vue'
import { useAuthStore } from '~/stores/auth'

const auth = useAuthStore()
const stats = ref({ uploads: 0, evaluations: 0, score: 0 })
const loading = ref(true)

onMounted(() => {
  setTimeout(() => {
    stats.value = { uploads: 12, evaluations: 5, score: 88 }
    loading.value = false
  }, 800)
})

function logout() {
  auth.logout()
  navigateTo('/login')
}

definePageMeta({
  middleware: 'auth'
})
</script>

<template>
  <v-app class="space-root">
    <!-- 🪐 TOP BAR -->
    <v-app-bar class="space-appbar" flat>
      <v-app-bar-title class="title">
        🪐 Personnel Evaluation
      </v-app-bar-title>

      <v-spacer />

      <v-menu>
        <template #activator="{ props }">
          <v-btn icon v-bind="props">
            <v-icon>mdi-account-circle-outline</v-icon>
          </v-btn>
        </template>
        <v-list>
          <v-list-item title="Profile" prepend-icon="mdi-account" />
          <v-list-item
            title="Logout"
            prepend-icon="mdi-logout"
            @click="logout"
          />
        </v-list>
      </v-menu>
    </v-app-bar>

    <!-- 🌌 CONTENT -->
    <v-main>
      <v-container class="py-10">
        <h2 class="greeting">
          สวัสดี {{ auth.user?.name || 'ผู้ใช้งาน' }} ✨
        </h2>

        <!-- 📊 STAT CARDS -->
        <v-row v-if="!loading" class="mt-6" dense>
          <v-col cols="12" md="4">
            <v-card class="space-card">
              <v-card-title>📁 ไฟล์หลักฐาน</v-card-title>
              <v-card-text class="stat">
                {{ stats.uploads }}
              </v-card-text>
            </v-card>
          </v-col>

          <v-col cols="12" md="4">
            <v-card class="space-card">
              <v-card-title>🛰️ การประเมิน</v-card-title>
              <v-card-text class="stat">
                {{ stats.evaluations }}
              </v-card-text>
            </v-card>
          </v-col>

          <v-col cols="12" md="4">
            <v-card class="space-card">
              <v-card-title>⭐ คะแนนเฉลี่ย</v-card-title>
              <v-card-text class="stat">
                {{ stats.score }}
              </v-card-text>
            </v-card>
          </v-col>
        </v-row>

        <v-skeleton-loader
          v-else
          type="card"
          class="mt-6"
        />

        <!-- 🚀 ACTION MENU -->
        <v-card class="space-card mt-10">
          <v-card-title class="action-title">
            เมนูการใช้งาน
          </v-card-title>

          <v-card-text class="actions">
            <v-btn
              color="primary"
              class="action-btn"
              block
            >
              อัปโหลดผลงาน
            </v-btn>

            <v-btn
              color="secondary"
              class="action-btn"
              block
            >
              การประเมิน
            </v-btn>

            <v-btn
              variant="outlined"
              class="action-btn"
              block
            >
              โปรไฟล์
            </v-btn>
          </v-card-text>
        </v-card>
      </v-container>
    </v-main>

    <!-- 🧾 FOOTER -->
    <v-footer class="space-footer">
      © 2025 VEC Skills — Soft Space Theme
    </v-footer>
  </v-app>
</template>

<style scoped>
/* 🌌 Root */
.space-root {
  background: linear-gradient(180deg, #0b1026, #120a2a);
  color: #eaeaff;
  min-height: 100vh;
}

/* 🪐 AppBar */
.space-appbar {
  background: rgba(162, 156, 188, 0.9);
  backdrop-filter: blur(6px);
}

/* Title */
.title {
  font-weight: 600;
  letter-spacing: 0.5px;
}

/* Greeting */
.greeting {
  font-size: 1.3rem;
  font-weight: 500;
}

/* ⭐ Card */
.space-card {
  border-radius: 18px;
  background: rgba(255, 255, 255, 0.84);
  backdrop-filter: blur(8px);
  box-shadow: 0 8px 30px rgba(110, 102, 127, 0.15);
}

/* Numbers */
.stat {
  font-size: 2.2rem;
  font-weight: bold;
  margin-top: 8px;
}

/* Actions */
.actions {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
}

.action-btn {
  font-weight: 500;
}

/* Footer */
.space-footer {
  background: transparent;
  color: #aaa;
  justify-content: center;
  padding: 12px;
}

/* ========================= */
/* 📱 MOBILE (390 x 844) */
/* ========================= */
@media (max-width: 420px) {

  .space-appbar {
    min-height: 56px;
    padding-left: 6px;
    padding-right: 6px;
  }

  .title {
    font-size: 0.95rem;
  }

  .greeting {
    font-size: 1.1rem;
    margin-bottom: 12px;
  }

  .space-card {
    border-radius: 16px;
  }

  .stat {
    font-size: 1.8rem;
    text-align: center;
  }

  .v-card-title {
    font-size: 0.95rem;
    text-align: center;
  }

  .actions {
    flex-direction: column;
    gap: 10px;
  }

  .action-btn {
    font-size: 0.95rem;
    padding: 12px;
  }

  .action-title {
    text-align: center;
    font-size: 1rem;
    padding-bottom: 0;
  }

  .space-footer {
    font-size: 0.75rem;
  }
}
</style>
