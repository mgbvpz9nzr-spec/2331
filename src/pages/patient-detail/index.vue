<template>
  <view class="page">
    <view class="topbar">
      <view>
        <text class="topbar__title">{{ patient?.name || "患者详情" }}</text>
        <text class="topbar__sub">{{ patient?.phone || "" }} {{ patient?.age ? ` · ${patient.age}岁` : "" }}</text>
      </view>
      <text class="pill">{{ activeTabLabel }}</text>
    </view>

    <view v-if="patient" class="profile-card card">
      <view>
        <text class="profile-name">{{ patient.name }}</text>
        <text class="muted">{{ patient.summary || patient.source || "暂无摘要" }}</text>
      </view>
      <view class="tag-row">
        <text v-for="tag in patient.tags || []" :key="tag" class="pill pill--blue">{{ tag }}</text>
      </view>
    </view>

    <scroll-view class="tabs" scroll-x>
      <text v-for="tab in tabs" :key="tab.key" :class="['tab', activeTab === tab.key ? 'tab--active' : '']" @click="activeTab = tab.key">{{ tab.label }}</text>
    </scroll-view>

    <view v-if="activeTab === 'overview'" class="section">
      <view class="data-card card" v-for="item in overviewItems" :key="item.label">
        <text class="data-label">{{ item.label }}</text>
        <text class="data-value">{{ item.value }}</text>
      </view>
    </view>

    <view v-if="activeTab === 'period'" class="section list">
      <view v-for="record in menstrualRecords" :key="record.id || record.startDate" class="record card">
        <text class="record-title">{{ record.startDate || record.date || "经期记录" }}</text>
        <text class="muted">痛感 {{ record.painLevel ?? "-" }} · {{ (record.symptoms || []).join("、") || record.notes || "未备注" }}</text>
      </view>
      <view v-if="!menstrualRecords.length" class="empty card">暂无经期记录</view>
    </view>

    <view v-if="activeTab === 'symptoms'" class="section list">
      <view v-for="item in symptomItems" :key="item.id || item.occurredAt" class="record card">
        <text class="record-title">{{ item.occurredAt || "症状记录" }}</text>
        <text class="muted">{{ (item.tags || []).join("、") || item.category || "症状" }} · 严重度 {{ item.severity ?? "-" }}</text>
      </view>
      <view v-if="!symptomItems.length" class="empty card">暂无症状记录</view>
    </view>

    <view v-if="activeTab === 'records'" class="section list">
      <view v-for="item in noteItems" :key="item.id || item.createdAt" class="record card">
        <text class="record-title">{{ item.authorName || "档案记录" }}</text>
        <text class="muted">{{ item.content }}</text>
      </view>
      <view v-if="!noteItems.length" class="empty card">暂无档案</view>
    </view>

    <view v-if="activeTab === 'chat'" class="section list">
      <view v-for="(item, index) in chatItems" :key="index" :class="['chat-row', item.role === 'assistant' ? 'chat-row--ai' : '']">
        <text>{{ item.content }}</text>
      </view>
      <view v-if="!chatItems.length" class="empty card">暂无 AI 对话</view>
    </view>

    <view v-if="activeTab === 'actions'" class="section action-stack">
      <view class="action-card card">
        <text class="action-title">创建随访 / 患者通知</text>
        <input v-model="followTitle" class="input" placeholder="随访标题" />
        <input v-model="followDate" class="input" placeholder="日期 YYYY-MM-DD" />
        <textarea v-model="followNote" class="textarea" placeholder="备注或通知内容" />
        <button class="btn-primary" @click="submitFollowUp">创建并通知</button>
      </view>

      <view class="action-card card">
        <text class="action-title">创建疗程</text>
        <picker :range="templateNames" @change="selectTemplate">
          <view class="picker-line">{{ selectedTemplate?.name || "选择疗程模板" }}</view>
        </picker>
        <input v-model="treatmentDate" class="input" placeholder="开始日期 YYYY-MM-DD" />
        <textarea v-model="treatmentNote" class="textarea" placeholder="个性化备注" />
        <button class="btn-secondary" @click="submitTreatment">创建疗程</button>
      </view>
    </view>
  </view>
</template>

<script setup lang="ts">
import { computed, ref } from "vue";
import { onLoad } from "@dcloudio/uni-app";
import {
  createFollowUp,
  createTreatment,
  getPatientDetail,
  getPatients,
  getTreatments,
  type Patient,
  type PatientDetail,
  type TreatmentTemplate,
} from "@/api/clinic";

const patientId = ref("");
const patient = ref<Patient | null>(null);
const detail = ref<PatientDetail | null>(null);
const templates = ref<TreatmentTemplate[]>([]);
const selectedTemplate = ref<TreatmentTemplate | null>(null);
const activeTab = ref("overview");

const followTitle = ref("复查随访");
const followDate = ref(new Date().toISOString().slice(0, 10));
const followNote = ref("");
const treatmentDate = ref(new Date().toISOString().slice(0, 10));
const treatmentNote = ref("");

const tabs = [
  { key: "overview", label: "基础" },
  { key: "period", label: "经期" },
  { key: "symptoms", label: "症状" },
  { key: "records", label: "档案" },
  { key: "chat", label: "AI历史" },
  { key: "actions", label: "处理" },
];

const activeTabLabel = computed(() => tabs.find((tab) => tab.key === activeTab.value)?.label || "");
const templateNames = computed(() => templates.value.map((item) => item.name));
const menstrualRecords = computed(() => detail.value?.menstrual?.records || detail.value?.menstrual?.items || []);
const symptomItems = computed(() => detail.value?.symptoms?.items || detail.value?.symptoms?.records || []);
const noteItems = computed(() => detail.value?.records?.records || detail.value?.records?.items || []);
const chatItems = computed(() => detail.value?.aiChat?.messages || []);

const overviewItems = computed(() => [
  { label: "来源", value: patient.value?.source || "-" },
  { label: "复查状态", value: patient.value?.revisitStatus || "-" },
  { label: "经期记录", value: `${menstrualRecords.value.length} 条` },
  { label: "症状记录", value: `${symptomItems.value.length} 条` },
  { label: "档案", value: `${noteItems.value.length} 条` },
  { label: "AI 对话", value: `${chatItems.value.length} 条` },
]);

onLoad(async (query) => {
  patientId.value = String(query?.id || "");
  await load();
});

async function load() {
  if (!patientId.value) return;
  const [patients, patientDetail, treatmentData] = await Promise.all([
    getPatients(),
    getPatientDetail(patientId.value),
    getTreatments().catch(() => ({ templates: [], treatments: [] })),
  ]);
  patient.value = patients.find((item) => item.id === patientId.value) || null;
  detail.value = patientDetail;
  templates.value = treatmentData.templates || [];
}

function selectTemplate(event: any) {
  selectedTemplate.value = templates.value[Number(event.detail.value)] || null;
}

async function submitFollowUp() {
  if (!patientId.value || !followTitle.value || !followDate.value) return;
  await createFollowUp({
    patientId: patientId.value,
    title: followTitle.value,
    dueDate: followDate.value,
    note: followNote.value,
    notificationContent: followNote.value,
    notify: true,
  });
  uni.showToast({ title: "已创建", icon: "success" });
}

async function submitTreatment() {
  if (!patientId.value || !selectedTemplate.value || !treatmentDate.value) {
    uni.showToast({ title: "请选择模板", icon: "none" });
    return;
  }
  await createTreatment({
    patientId: patientId.value,
    templateId: selectedTemplate.value.id,
    startDate: treatmentDate.value,
    notes: treatmentNote.value,
    periodNotApplicable: true,
  });
  uni.showToast({ title: "已创建", icon: "success" });
}
</script>

<style lang="scss" scoped>
.profile-card {
  padding: 28rpx;
}

.profile-name {
  display: block;
  color: #17202a;
  font-size: 34rpx;
  font-weight: 900;
}

.tag-row {
  display: flex;
  flex-wrap: wrap;
  gap: 10rpx;
  margin-top: 18rpx;
}

.tabs {
  margin: 22rpx -28rpx 0;
  padding: 0 28rpx;
  white-space: nowrap;
}

.tab {
  display: inline-flex;
  margin-right: 14rpx;
  padding: 16rpx 24rpx;
  border-radius: 999rpx;
  background: #fff;
  color: #697586;
  font-size: 24rpx;
  font-weight: 800;
}

.tab--active {
  background: #0f766e;
  color: #fff;
}

.data-card {
  display: flex;
  justify-content: space-between;
  margin-bottom: 14rpx;
  padding: 24rpx;
}

.data-label {
  color: #697586;
}

.data-value {
  color: #17202a;
  font-weight: 900;
}

.list {
  display: grid;
  gap: 14rpx;
}

.record {
  padding: 24rpx;
}

.record-title {
  display: block;
  margin-bottom: 6rpx;
  color: #17202a;
  font-weight: 900;
}

.chat-row {
  max-width: 86%;
  margin-bottom: 16rpx;
  border-radius: 22rpx 22rpx 22rpx 6rpx;
  background: #fff;
  padding: 20rpx;
  color: #17202a;
  font-size: 24rpx;
}

.chat-row--ai {
  margin-left: auto;
  border-radius: 22rpx 22rpx 6rpx 22rpx;
  background: #dff7f2;
}

.action-stack {
  display: grid;
  gap: 20rpx;
}

.action-card {
  display: grid;
  gap: 16rpx;
  padding: 26rpx;
}

.action-title {
  color: #17202a;
  font-size: 30rpx;
  font-weight: 900;
}

.picker-line {
  min-height: 84rpx;
  border: 1rpx solid rgba(16, 24, 40, 0.08);
  border-radius: 20rpx;
  background: #fbfcfd;
  padding: 22rpx;
  color: #17202a;
}

.empty {
  padding: 42rpx;
  color: #697586;
  text-align: center;
}
</style>
