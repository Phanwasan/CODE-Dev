<script setup>
import { ref, onMounted, computed } from 'vue'
import { useRouter } from 'vue-router'
import { useMenu } from '~/composables/useMenu'
import { useAuthStore } from '~/stores/auth'

const router = useRouter()
const drawer = ref(true)
const authStore = useAuthStore()

const role = computed(() => authStore.user?.role || '')
const { menu } = useMenu(role)

const userProfile = computed(() => ({
  name: authStore.user?.name_th || 'Guest',
  email: authStore.user?.email || '',
  initials: (authStore.user?.name_th || 'G').charAt(0)
}))

onMounted(() => {
  authStore.hydrateFromStorage()
})

const logout = () => {
  authStore.logout()
  router.push('/login')
}
</script>

<template>
  <v-app class="cyber-bg">

    <!-- SIDEBAR -->
    <v-navigation-drawer v-model="drawer" width="280" class="cyber-drawer">
      <div class="pa-4 d-flex align-center cyber-header">
        <v-avatar class="neon-avatar mr-3" rounded="lg">
          <v-icon icon="mdi-shield-account" />
        </v-avatar>
        <div> 
          <div class="neon-text font-weight-bold"></div>
          <div class="neon-sub text-caption"></div>
        </div>
      </div>

      <v-divider class="cyber-divider" />

      <v-list nav density="comfortable">
        <template v-for="(section, i) in menu" :key="i">
          <div v-if="section.label" class="cyber-section px-4 py-2">
            {{ section.label }}
          </div>

          <v-list-item
            v-for="(it, j) in section.items"
            :key="j"
            :to="it.to"
            :prepend-icon="it.icon"
            :title="it.label"
            class="cyber-item"
            rounded="lg"
          />
        </template>
      </v-list>

      <template #append>
        <div class="pa-4">
          <v-btn block class="neon-btn" prepend-icon="mdi-logout" @click="logout">
            ออกจากระบบ
          </v-btn>
        </div>
      </template>
    </v-navigation-drawer>

    <!-- TOP BAR -->
    <v-app-bar class="cyber-appbar">
      <v-app-bar-nav-icon @click="drawer = !drawer" />
      <v-toolbar-title class="neon-title">ประเมินบุคลากร</v-toolbar-title>
      <v-spacer />

      <v-menu location="bottom end">
        <template #activator="{ props }">
          <v-btn icon v-bind="props">
            <v-avatar class="neon-avatar" size="36">
              {{ userProfile.initials }}
            </v-avatar>
          </v-btn>
        </template>

        <v-list class="cyber-popup">
          <v-list-item :title="userProfile.name" :subtitle="userProfile.email" />
          <v-divider />
          <v-list-item prepend-icon="mdi-logout" title="ออกจากระบบ" @click="logout" />
        </v-list>
      </v-menu>
    </v-app-bar>

    <!-- MAIN -->
    <v-main>
      <v-container fluid class="pa-6">
        <slot />
      </v-container>
      <v-footer class="cyber-footer">
        © 2025 VEC Skills — Cyber Evaluation System
      </v-footer>
    </v-main>

  </v-app>    
</template>

<style scoped>
.cyber-bg {
  background: radial-gradient(circle at top, #b096c7ff, #05000f);
}

.cyber-drawer {
  background: rgba(255, 244, 244, 0.85);
  backdrop-filter: blur(14px);
}

.cyber-header {
  border-bottom: 1px solid rgba(0,255,255,0.3);
}

.neon-avatar {
  background: linear-gradient(135deg, #7f00ff, #00eaff);
  box-shadow: 0 0 12px #fbffffff;
}

.neon-text,
.neon-title {
  color: #00eaff;
  text-shadow: 0 0 8px #00eaff;
}

.neon-sub {
  color: #b388ff;
}

.cyber-section {
  color: #ff4ecd;
  font-size: 12px;
  letter-spacing: 1px;
}

.cyber-item:hover {
  background: rgba(255, 255, 255, 0.15);
}

.cyber-appbar {
  background: rgba(10,0,30,0.9);
  backdrop-filter: blur(12px);
}

.neon-btn {
  color: #ff4ecd;
  border: 1px solid #ff4ecd;
  box-shadow: 0 0 10px #ff4ecd;
}

.cyber-footer {
  text-align: center;
  color: rgba(0,255,255,0.6);
}
</style>
