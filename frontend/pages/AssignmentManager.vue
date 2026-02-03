<template>
  <div class="pa-4 space-bg">
    <v-row>

      <!-- ================= FORM ================= -->
      <v-col cols="12" md="4">
        <v-card rounded="xl" class="glass-card h-100">
          <v-card-item>
            <v-card-title
              class="font-weight-bold"
              :class="isEditing ? 'text-amber-lighten-2' : 'text-indigo-lighten-2'"
            >
              <v-icon
                :icon="isEditing ? 'mdi-pencil-box' : 'mdi-link-variant-plus'"
                start
              />
              {{ isEditing ? 'แก้ไขการจับคู่' : 'จับคู่การประเมิน' }}
            </v-card-title>
            <v-card-subtitle>
              เลือกรอบ / กรรมการ / ผู้รับการประเมิน
            </v-card-subtitle>
          </v-card-item>

          <v-divider />

          <v-card-text class="d-flex flex-column gap-4">

            <v-select
              v-model="selectedPeriod"
              :items="periods"
              item-title="name_th"
              item-value="id"
              label="รอบการประเมิน"
              prepend-inner-icon="mdi-calendar-clock"
              variant="outlined"
              :loading="loading"
            />

            <v-autocomplete
              v-model="form.evaluator_id"
              :items="evaluators"
              item-title="name_th"
              item-value="id"
              label="กรรมการ (Evaluator)"
              prepend-inner-icon="mdi-account-tie"
              variant="outlined"
              clearable
              :loading="loading"
            />

            <v-autocomplete
              v-model="form.evaluatee_id"
              :items="evaluatees"
              item-title="name_th"
              item-value="id"
              label="ผู้รับการประเมิน"
              prepend-inner-icon="mdi-account-school"
              variant="outlined"
              clearable
              :custom-filter="filterByDept"
              :loading="loading"
            />

            <v-btn
              block
              size="large"
              rounded="pill"
              :color="isEditing ? 'amber-lighten-2' : 'indigo-lighten-2'"
              :disabled="!isValidForm || loading"
              :loading="submitting"
              @click="saveAssignment"
            >
              {{ isEditing ? 'บันทึกการแก้ไข' : 'จับคู่การประเมิน' }}
            </v-btn>

            <v-btn
              v-if="isEditing"
              block
              variant="text"
              color="grey-lighten-1"
              @click="cancelEdit"
            >
              ยกเลิก
            </v-btn>

          </v-card-text>
        </v-card>
      </v-col>

      <!-- ================= DESKTOP TABLE ================= -->
      <v-col cols="12" md="8" class="d-none d-md-block">
        <v-card rounded="xl" class="glass-card h-100">
          <v-data-table
            :headers="headers"
            :items="filteredAssignments"
            :search="search"
            hover
          >
            <template #top>
              <v-toolbar flat>
                <v-toolbar-title class="font-weight-bold">
                  รายการจับคู่ ({{ filteredAssignments.length }})
                </v-toolbar-title>
                <v-spacer />
                <v-text-field
                  v-model="search"
                  prepend-inner-icon="mdi-magnify"
                  label="ค้นหา"
                  density="compact"
                  variant="outlined"
                  style="max-width: 240px"
                />
              </v-toolbar>
            </template>

            <template #item.evaluator="{ item }">
              <strong>{{ item.evaluator_name }}</strong>
              <div class="text-caption">{{ item.evaluator_role }}</div>
            </template>

            <template #item.arrow>
              <v-icon>mdi-arrow-right</v-icon>
            </template>

            <template #item.evaluatee="{ item }">
              <strong>{{ item.evaluatee_name }}</strong>
              <div class="text-caption">{{ item.evaluatee_dept }}</div>
            </template>

            <template #item.actions="{ item }">
              <v-btn icon="mdi-pencil" variant="text" @click="editAssignment(item)" />
              <v-btn icon="mdi-delete" variant="text" color="red" @click="removeAssignment(item.id)" />
            </template>
          </v-data-table>
        </v-card>
      </v-col>

      <!-- ================= MOBILE LIST ================= -->
      <v-col cols="12" class="d-md-none">
        <v-card
          v-for="item in filteredAssignments"
          :key="item.id"
          rounded="xl"
          class="glass-card mb-4"
        >
          <v-card-text>
            <div class="mb-2">
              <strong>Evaluator:</strong> {{ item.evaluator_name }}
            </div>
            <div class="mb-2">
              <strong>Evaluatee:</strong> {{ item.evaluatee_name }}
            </div>
            <div class="text-caption mb-3">
              {{ item.evaluatee_dept || '-' }}
            </div>

            <v-btn
              block
              size="small"
              color="amber-lighten-2"
              @click="editAssignment(item)"
            >
              แก้ไข
            </v-btn>

            <v-btn
              block
              size="small"
              variant="outlined"
              color="red-lighten-2"
              class="mt-2"
              @click="removeAssignment(item.id)"
            >
              ลบ
            </v-btn>
          </v-card-text>
        </v-card>
      </v-col>

    </v-row>

    <v-snackbar v-model="snackbar" :color="snackbarColor">
      {{ snackbarText }}
    </v-snackbar>
  </div>
</template>

