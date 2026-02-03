<template>
  <v-container fluid class="space-bg pa-6">

    <!-- ===== LOADING OVERLAY ===== -->
    <v-overlay :model-value="loading" class="align-center justify-center">
      <v-progress-circular
        indeterminate
        size="64"
        color="deep-purple-lighten-2"
      />
    </v-overlay>

    <!-- ===== HEADER ===== -->
    <v-card class="glass-card mb-6" rounded="xl">
      <div class="d-flex align-center pa-4 space-header">
        <v-avatar color="white" class="mr-3">
          <span class="text-h6 font-weight-bold text-deep-purple">
            {{ userInitials }}
          </span>
        </v-avatar>

        <div>
          <div class="text-h6 font-weight-bold text-white">
            ส่งผลงานการประเมิน
          </div>
          <div class="text-caption text-purple-lighten-4">
            ผู้รับการประเมิน: {{ currentUser.name_th }}
            | แผนก: {{ currentUser.dept_id || '-' }}
          </div>
        </div>
      </div>
    </v-card>

    <!-- ===== CONTENT ===== -->
    <div v-if="!loading">

      <v-expansion-panels multiple variant="accordion">

        <v-expansion-panel
          v-for="(topic, tIndex) in evaluationData"
          :key="topic.id"
          class="glass-card mb-3"
          rounded="xl"
        >
          <!-- ===== TOPIC HEADER ===== -->
          <v-expansion-panel-title>
            <div class="d-flex align-center w-100">
              <span class="text-subtitle-1 font-weight-bold text-purple-lighten-3 mr-auto">
                {{ topic.title_th }}
              </span>

              <v-chip
                size="small"
                :color="isTopicComplete(topic) ? 'green-lighten-2' : 'grey-lighten-1'"
                variant="flat"
              >
                {{ getTopicProgress(topic) }}
              </v-chip>
            </div>
          </v-expansion-panel-title>

          <!-- ===== TOPIC CONTENT ===== -->
          <v-expansion-panel-text>
            <v-list class="pa-0 bg-transparent" lines="two">

              <template
                v-for="(indicator, iIndex) in topic.indicators"
                :key="indicator.id"
              >
                <v-list-item class="px-0">

                  <!-- ===== INDICATOR INFO ===== -->
                  <div class="mb-2">
                    <v-list-item-title class="font-weight-medium mb-1 text-white text-wrap">
                      <v-chip
                        size="x-small"
                        class="space-chip mr-2"
                        label
                      >
                        {{ indicator.code }}
                      </v-chip>
                      {{ indicator.name_th }}
                    </v-list-item-title>

                    <v-list-item-subtitle class="text-grey-lighten-2 text-wrap">
                      {{ indicator.description }}
                    </v-list-item-subtitle>

                    <!-- ===== UPLOADED FILES ===== -->
                    <div
                      v-if="indicator.uploaded_files && indicator.uploaded_files.length > 0"
                      class="d-flex flex-wrap gap-2 mt-2"
                    >
                      <v-chip
                        v-for="file in indicator.uploaded_files"
                        :key="file.id"
                        color="green-lighten-2"
                        variant="tonal"
                        size="small"
                        closable
                        @click:close="deleteFile(file.id, indicator)"
                      >
                        <v-icon start icon="mdi-file-check" />
                        {{ file.file_name }}
                      </v-chip>
                    </div>
                  </div>

                  <!-- ===== ACTION AREA ===== -->
                  <template #append>
                    <div
                      class="d-flex align-center mt-2"
                      style="width: 100%; min-width: 360px; gap: 10px;"
                    >

                      <!-- SELECT EVIDENCE -->
                      <v-select
                        v-if="indicator.allowed_evidence.length > 1"
                        v-model="indicator.selectedEvidenceType"
                        :items="indicator.allowed_evidence"
                        item-title="name_th"
                        item-value="id"
                        label="ประเภทเอกสาร"
                        density="compact"
                        variant="outlined"
                        hide-details
                        style="width: 160px"
                      />

                      <!-- SINGLE EVIDENCE -->
                      <div
                        v-else
                        class="d-flex flex-column align-end justify-center"
                        style="width: 150px"
                      >
                        <span class="text-caption text-grey-lighten-2">
                          สิ่งที่ต้องส่ง
                        </span>
                        <v-chip
                          size="x-small"
                          variant="tonal"
                          color="deep-purple-lighten-2"
                        >
                          {{ indicator.allowed_evidence[0]?.name_th || 'เอกสาร' }}
                        </v-chip>
                      </div>

                      <!-- FILE INPUT -->
                      <v-file-input
                        v-model="indicator.tempFile"
                        :loading="uploadingId === indicator.id"
                        :disabled="uploadingId === indicator.id"
                        label="เลือกไฟล์"
                        prepend-inner-icon="mdi-paperclip"
                        variant="outlined"
                        density="compact"
                        hide-details
                        single-line
                        class="flex-1"
                        @update:modelValue="handleFileUpload(indicator)"
                      />
                    </div>
                  </template>

                </v-list-item>

                <v-divider
                  v-if="iIndex < topic.indicators.length - 1"
                  class="my-3"
                />
              </template>

            </v-list>
          </v-expansion-panel-text>

        </v-expansion-panel>
      </v-expansion-panels>

      <!-- ===== EMPTY STATE ===== -->
      <v-alert
        v-if="evaluationData.length === 0"
        type="info"
        variant="tonal"
        class="mt-6 glass-card"
      >
        ไม่พบรายการประเมินสำหรับปีการศึกษานี้
      </v-alert>

    </div>
  </v-container>
</template>

<script>
import axios from 'axios'

export default {
  name: "EvidenceSubmission",
  data() {
    return {
      currentUser: { name_th: 'User', role: '', dept_id: '', id: null },
      currentPeriodId: null,
      currentPeriodName: '',
      token: '',
      loading: true,
      uploadingId: null,
      evaluationData: []
    }
  },
  computed: {
    userInitials() {
      return this.currentUser.name_th
        ? this.currentUser.name_th.charAt(0)
        : 'U'
    }
  },
  mounted() {
    this.initPage()
  },
  methods: {
    getTopicProgress(topic) {
      const completed = topic.indicators.filter(
        i => i.uploaded_files && i.uploaded_files.length > 0
      ).length
      return `${completed} / ${topic.indicators.length}`
    },
    isTopicComplete(topic) {
      const completed = topic.indicators.filter(
        i => i.uploaded_files && i.uploaded_files.length > 0
      ).length
      return completed === topic.indicators.length && topic.indicators.length > 0
    },
    parseJwt(token) {
      try {
        const base64 = token.split('.')[1]
        return JSON.parse(atob(base64))
      } catch {
        return {}
      }
    },

    async initPage() {
      const token = localStorage.getItem('token')
      if (!token) {
        alert('กรุณาเข้าสู่ระบบก่อน')
        this.$router.push('/login')
        return
      }
      this.token = token

      const userStr = localStorage.getItem('user_info')
      if (userStr) {
        try { this.currentUser = JSON.parse(userStr) } catch {}
      }

      if (!this.currentUser.id) {
        const decoded = this.parseJwt(token)
        this.currentUser = {
          id: decoded.id || decoded.sub,
          name_th: decoded.name || 'ผู้ใช้งาน',
          dept_id: decoded.dept_id || '-',
          role: decoded.role || 'user'
        }
      }

      try {
        const periodRes = await axios.get(
          'http://localhost:7000/api/evaluatee/current-period'
        )
        this.currentPeriodId = periodRes.data.id
        await this.fetchEvaluationData()
      } catch {
        alert('ไม่สามารถดึงข้อมูลปีการศึกษาได้')
        this.loading = false
      }
    },

    async fetchEvaluationData() {
      try {
        const res = await axios.get(
          'http://localhost:7000/api/evaluatee/form-data',
          {
            headers: { Authorization: `Bearer ${this.token}` },
            params: { period_id: this.currentPeriodId }
          }
        )
        this.evaluationData = res.data
        this.processEvaluationData()
      } finally {
        this.loading = false
      }
    },

    processEvaluationData() {
      this.evaluationData.forEach(topic => {
        topic.indicators.forEach(ind => {
          ind.tempFile = null
          ind.selectedEvidenceType =
            ind.allowed_evidence.length === 1
              ? ind.allowed_evidence[0].id
              : null
        })
      })
    },

    async handleFileUpload(indicator) {
      const file = Array.isArray(indicator.tempFile)
        ? indicator.tempFile[0]
        : indicator.tempFile
      if (!file) return

      if (!indicator.selectedEvidenceType) {
        alert('กรุณาเลือกประเภทเอกสารก่อน')
        indicator.tempFile = null
        return
      }

      this.uploadingId = indicator.id

      const formData = new FormData()
      formData.append('file', file)
      formData.append('period_id', this.currentPeriodId)
      formData.append('evaluatee_id', this.currentUser.id)
      formData.append('indicator_id', indicator.id)
      formData.append('evidence_type_id', indicator.selectedEvidenceType)

      try {
        const res = await axios.post(
          'http://localhost:7000/api/upload/file',
          formData,
          {
            headers: {
              Authorization: `Bearer ${this.token}`,
              'Content-Type': 'multipart/form-data'
            }
          }
        )
        indicator.uploaded_files.push({
          id: res.data.id || res.data.insertId,
          file_name: file.name
        })
        indicator.tempFile = null
      } catch {
        alert('อัปโหลดไม่สำเร็จ')
      } finally {
        this.uploadingId = null
      }
    },

    async deleteFile(fileId, indicator) {
      if (!confirm('ต้องการลบไฟล์นี้ใช่ไหม?')) return
      await axios.delete(
        `http://localhost:7000/api/upload/file/${fileId}`,
        { headers: { Authorization: `Bearer ${this.token}` } }
      )
      indicator.uploaded_files =
        indicator.uploaded_files.filter(f => f.id !== fileId)
    }
  }
}

definePageMeta({ middleware: 'auth' })
</script>

<style scoped>
/* ===== SPACE BACKGROUND ===== */
.space-bg {
  min-height: 100vh;
  background: radial-gradient(circle at top, #2b1055, #090a1a 70%);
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

/* ===== CHIP ===== */
.space-chip {
  background: linear-gradient(135deg, #ff9a9e, #fad0c4);
  color: #2b1055;
  font-weight: bold;
}
</style>
