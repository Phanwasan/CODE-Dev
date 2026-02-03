<script setup>
import { ref, computed } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { useDisplay } from 'vuetify'
import { useAuthStore } from '~/stores/auth'

const { smAndDown } = useDisplay()
const route = useRoute()
const router = useRouter()
const config = useRuntimeConfig()
const authStore = useAuthStore()

const assignmentId = route.query.id

const evidenceDialog = ref(false)
const currentIndicator = ref(null)
const currentFile = ref(null)

/* ✅ ปิด panel ทั้งหมดตอนเริ่ม */
const openPanels = ref([])

/* ---------------- FETCH ---------------- */
const { data: apiResponse, pending } = await useFetch(
  `${config.public.apiBase}/api/evaluator/assessments/${assignmentId}`,
  { headers: { Authorization: `Bearer ${authStore.token}` } }
)

const assignmentInfo = computed(() => apiResponse.value?.assignment_info || {})
const evaluationForm = computed(() => apiResponse.value?.form_data || [])

/* ---------------- PROGRESS ---------------- */
const progress = computed(() => {
  let total = 0, filled = 0
  evaluationForm.value.forEach(t =>
    t.indicators.forEach(i => {
      total++
      if ((i.type === 'score_1_4' && i.score) ||
          (i.type === 'yes_no' && i.yes_no_val !== null)) filled++
    })
  )
  return total === 0 ? 0 : Math.round((filled / total) * 100)
})

/* ---------------- ACTIONS ---------------- */
const openEvidence = (indicator) => {
  currentIndicator.value = indicator
  currentFile.value = null
  evidenceDialog.value = true
}

const submitEvaluation = async () => {
  try {
    const results = []
    evaluationForm.value.forEach(topic =>
      topic.indicators.forEach(item => {
        if (item.score || item.yes_no_val !== null || item.note) {
          results.push({
            indicator_id: item.id,
            score: item.score,
            value_yes_no: item.yes_no_val,
            notes: item.note
          })
        }
      })
    )

    await $fetch(`${config.public.apiBase}/api/evaluator/submit`, {
      method: 'POST',
      headers: { Authorization: `Bearer ${authStore.token}` },
      body: {
        assignment_id: assignmentId,
        results,
        status: progress.value === 100 ? 'completed' : 'in_progress'
      }
    })

    alert('บันทึกข้อมูลเรียบร้อย')
    router.push('/assess-hybrid')
  } catch (err) {
    alert(err.data?.message || err.message)
  }
}
</script>

<template>
  <!-- LOADING -->
  <div v-if="pending" class="d-flex justify-center align-center h-screen">
    <v-progress-circular indeterminate size="64" color="indigo"/>
  </div>

  <v-container v-else class="pb-16">

    <!-- HEADER -->
    <v-card class="mb-6 bg-indigo-darken-2 rounded-xl">
      <v-card-item>
        <div class="d-flex align-center">
          <v-avatar color="white" size="56" class="mr-4">
            <span class="text-indigo-darken-2 text-h5 font-weight-bold">
              {{ assignmentInfo.evaluatee?.charAt(0) }}
            </span>
          </v-avatar>

          <div>
            <div class="text-h6">{{ assignmentInfo.evaluatee }}</div>
            <div class="text-caption text-indigo-lighten-4">
              {{ assignmentInfo.position }} | {{ assignmentInfo.department }}
            </div>
          </div>

          <v-spacer/>

          <div class="d-none d-sm-block text-right">
            <div class="text-caption">ความคืบหน้า</div>
            <div class="text-h4 font-weight-bold">{{ progress }}%</div>
          </div>
        </div>
      </v-card-item>

      <v-progress-linear
        :model-value="progress"
        height="6"
        color="green-accent-3"
      />
    </v-card>

    <!-- FORM -->
    <v-expansion-panels v-model="openPanels" multiple>
      <v-expansion-panel
        v-for="topic in evaluationForm"
        :key="topic.id"
        class="mb-4 rounded-lg border"
      >
        <v-expansion-panel-title class="bg-grey-lighten-5 font-weight-bold">
          {{ topic.code }} : {{ topic.title }}
        </v-expansion-panel-title>

        <v-expansion-panel-text eager>
          <div
            v-for="(item, idx) in topic.indicators"
            :key="item.id"
            class="py-4"
            :class="{ 'border-b': idx !== topic.indicators.length - 1 }"
          >
            <v-row>
              <!-- INFO -->
              <v-col cols="12" md="6">
                <v-chip size="small" class="mb-2">{{ item.code }}</v-chip>
                <div class="font-weight-medium">{{ item.name }}</div>
                <div class="text-caption text-grey">{{ item.desc }}</div>

                <v-btn
                  v-if="item.files?.length"
                  size="small"
                  class="mt-2"
                  prepend-icon="mdi-paperclip"
                  @click="openEvidence(item)"
                >
                  หลักฐาน ({{ item.files.length }})
                </v-btn>
              </v-col>

              <!-- INPUT -->
              <v-col cols="12" md="6">
                <v-card variant="outlined" class="pa-4 bg-grey-lighten-5">

                  <!-- SCORE -->
                  <div v-if="item.type === 'score_1_4'">
                    <div class="d-flex justify-space-between text-caption mb-1">
                      <span>คะแนน</span>
                      <strong v-if="item.score">{{ item.score }}/4</strong>
                    </div>
                    <v-slider
                      v-model="item.score"
                      :min="1"
                      :max="4"
                      step="1"
                      show-ticks="always"
                      thumb-label
                      color="indigo"
                    />
                  </div>

                  <!-- YES / NO -->
                  <v-btn-toggle
                    v-else
                    v-model="item.yes_no_val"
                    mandatory
                    class="w-100"
                  >
                    <v-btn value="1" color="success" class="flex-1">ผ่าน</v-btn>
                    <v-btn value="0" color="error" class="flex-1">ไม่ผ่าน</v-btn>
                  </v-btn-toggle>

                  <v-text-field
                    v-model="item.note"
                    label="ความคิดเห็นเพิ่มเติม"
                    variant="underlined"
                    density="compact"
                    class="mt-2"
                  />
                </v-card>
              </v-col>
            </v-row>
          </div>
        </v-expansion-panel-text>
      </v-expansion-panel>
    </v-expansion-panels>

    <!-- FOOTER -->
    <v-footer class="sticky-footer">
      <v-btn
        block
        size="large"
        color="indigo-darken-2"
        prepend-icon="mdi-content-save-check"
        :disabled="progress === 0"
        @click="submitEvaluation"
      >
        บันทึก ({{ progress }}%)
      </v-btn>
    </v-footer>

    <!-- EVIDENCE DIALOG -->
    <v-dialog v-model="evidenceDialog" fullscreen>
      <v-card v-if="currentIndicator">
        <v-toolbar density="compact">
          <v-btn icon="mdi-close" @click="evidenceDialog=false"/>
          <v-toolbar-title>{{ currentIndicator.code }} หลักฐาน</v-toolbar-title>
        </v-toolbar>

        <v-card-text class="pa-0">
          <v-list>
            <v-list-item
              v-for="(file,i) in currentIndicator.files"
              :key="i"
              @click="currentFile=file"
            >
              <v-icon start>
                {{ file.type === 'pdf' ? 'mdi-file-pdf-box' : 'mdi-image' }}
              </v-icon>
              {{ file.name }}
            </v-list-item>
          </v-list>

          <v-divider/>

          <div class="pa-4 text-center">
            <v-img
              v-if="currentFile?.type==='image'"
              :src="currentFile.url"
              max-height="400"
              contain
            />
            <iframe
              v-else-if="currentFile?.type==='pdf'"
              :src="currentFile.url"
              style="width:100%;height:400px;border:none;"
            />
          </div>
        </v-card-text>
      </v-card>
    </v-dialog>

  </v-container>
</template>

<style scoped>
.sticky-footer {
  position: sticky;
  bottom: env(safe-area-inset-bottom);
  background: white;
  padding: 12px;
  z-index: 10;
}
</style>
