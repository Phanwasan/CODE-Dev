<script setup>
import { ref, computed } from 'vue'
import { useDisplay } from 'vuetify'

/* ---------------- DISPLAY ---------------- */
const { smAndDown } = useDisplay()

/* ---------------- MOCK DATA ---------------- */
const assignmentInfo = ref({
  id: 6,
  evaluator: 'อ.สมชาย ใจดี',
  evaluatee: 'นายรักเรียน เพียรศึกษา',
  period: 'ภาคเรียนที่ 2/2567',
  department: 'เทคโนโลยีสารสนเทศ'
})

const evaluationForm = ref([
  {
    id: 1,
    code: 'TOP1',
    title: 'ด้านการจัดการเรียนการสอน',
    description: 'คุณภาพการวางแผนการสอน สื่อการสอน การวัดผล และผลสัมฤทธิ์',
    indicators: [
      { id: 1, code: 'T1-PLAN', name: 'แผนการจัดการเรียนรู้', desc: 'แผนการสอนสอดคล้องมาตรฐาน', type: 'score_1_4', score: null, note: '' },
      { id: 2, code: 'T1-MEDIA', name: 'สื่อการเรียนรู้', desc: 'ใบงาน/มัลติมีเดียเหมาะสม', type: 'score_1_4', score: null, note: '' },
      { id: 4, code: 'T1-REFLECT', name: 'บันทึกหลังการสอน', desc: 'สะท้อนผลการสอน', type: 'yes_no', yes_no_val: null, note: '' }
    ]
  }
])

/* ---------------- LOGIC ---------------- */
const progress = computed(() => {
  let total = 0, filled = 0
  evaluationForm.value.forEach(t =>
    t.indicators.forEach(i => {
      total++
      if (i.type === 'score_1_4' && i.score !== null) filled++
      if (i.type === 'yes_no' && i.yes_no_val !== null) filled++
    })
  )
  return Math.round((filled / total) * 100)
})

const submitEvaluation = () => {
  alert('บันทึกการประเมินเรียบร้อย')
}

const openPanels = ref([0])
</script>

<template>
  <v-container fluid class="space-bg pb-16">

    <!-- HEADER -->
    <v-card class="glass-card mb-6" rounded="xl">
      <div class="pa-5 d-flex align-center">
        <v-avatar class="space-avatar-lg mr-4">
          {{ assignmentInfo.evaluatee.charAt(0) }}
        </v-avatar>
        <div>
          <div class="text-h6 text-white font-weight-bold">
            {{ assignmentInfo.evaluatee }}
          </div>
          <div class="text-caption text-purple-lighten-3">
            {{ assignmentInfo.department }}
          </div>
          <div class="text-caption text-indigo-lighten-3">
            {{ assignmentInfo.period }}
          </div>
        </div>
      </div>

      <div class="px-5 pb-4">
        <div class="d-flex justify-space-between text-caption text-purple-lighten-3">
          <span>ความคืบหน้า</span>
          <span>{{ progress }}%</span>
        </div>
        <v-progress-linear
          :model-value="progress"
          height="10"
          rounded
          color="deep-purple-accent-3"
        />
      </div>
    </v-card>

    <!-- TOPICS -->
    <v-expansion-panels v-model="openPanels" multiple>
      <v-expansion-panel
        v-for="topic in evaluationForm"
        :key="topic.id"
        class="glass-card mb-4"
      >
        <v-expansion-panel-title>
          <span class="text-indigo-lighten-2 mr-2">{{ topic.code }}</span>
          {{ topic.title }}
        </v-expansion-panel-title>

        <v-expansion-panel-text>
          <div class="text-caption text-purple-lighten-3 mb-4">
            {{ topic.description }}
          </div>

          <div
            v-for="ind in topic.indicators"
            :key="ind.id"
            class="indicator-row"
          >
            <v-row>
              <!-- INFO -->
              <v-col cols="12" md="7">
                <v-chip size="x-small" color="deep-purple" class="mb-2">
                  {{ ind.code }}
                </v-chip>
                <div class="text-white font-weight-medium">
                  {{ ind.name }}
                </div>
                <div class="text-caption text-purple-lighten-4">
                  {{ ind.desc }}
                </div>
              </v-col>

              <!-- INPUT -->
              <v-col cols="12" md="5">
                
                <!-- SCORE -->
                <v-btn-toggle
                  v-if="ind.type === 'score_1_4'"
                  v-model="ind.score"
                  mandatory
                  divided
                  class="w-100"
                  :class="smAndDown ? 'mobile-score' : ''"
                  color="deep-purple-accent-3"
                >
                  <v-btn v-for="n in 4" :key="n" :value="n">{{ n }}</v-btn>
                </v-btn-toggle>

                <!-- YES / NO -->
                <v-btn-toggle
                  v-else
                  v-model="ind.yes_no_val"
                  mandatory
                  class="w-100 mt-1"
                >
                  <v-btn value="yes" class="flex-1" color="success">ผ่าน</v-btn>
                  <v-btn value="no" class="flex-1" color="error">ไม่ผ่าน</v-btn>
                </v-btn-toggle>

                <!-- NOTE -->
                <v-text-field
                  v-model="ind.note"
                  placeholder="หมายเหตุเพิ่มเติม"
                  variant="underlined"
                  density="comfortable"
                  hide-details
                  class="mt-2"
                />
              </v-col>
            </v-row>
          </div>

        </v-expansion-panel-text>
      </v-expansion-panel>
    </v-expansion-panels>

    <!-- FOOTER -->
    <v-footer class="glass-footer">
      <v-btn
        block
        size="large"
        rounded="pill"
        class="glow-btn"
        color="deep-purple-accent-3"
        :disabled="progress < 100"
        @click="submitEvaluation"
      >
        บันทึกการประเมิน
      </v-btn>
    </v-footer>

  </v-container>
</template>

<style scoped>
/* BG */
.space-bg {
  background: radial-gradient(circle at top, #2b1055, #090a1a 75%);
  min-height: 100vh;
}

/* GLASS */
.glass-card {
  background: rgba(255,255,255,0.08);
  backdrop-filter: blur(14px);
  border: 1px solid rgba(255,255,255,0.15);
}

/* AVATAR */
.space-avatar-lg {
  width: 60px;
  height: 60px;
  background: linear-gradient(135deg,#a18cd1,#fbc2eb);
  color: #2b1055;
  font-size: 26px;
  font-weight: bold;
}

/* INDICATOR */
.indicator-row {
  padding: 16px 0;
  border-bottom: 1px dashed rgba(255,255,255,0.2);
}

/* MOBILE SCORE GRID */
.mobile-score {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
}

/* FOOTER */
.glass-footer {
  position: sticky;
  bottom: env(safe-area-inset-bottom);
  background: rgba(15,15,35,0.9);
  backdrop-filter: blur(12px);
  padding: 14px;
}

.glow-btn {
  box-shadow: 0 0 20px rgba(180,120,255,.7);
}
</style>
