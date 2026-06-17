<template>
  <view class="page">
    <view class="ehr-header card">
      <view class="ehr-main">
        <text class="ehr-name">{{ patient?.name || "读取中..." }}</text>
        <text class="ehr-meta">{{ patient?.phone || "无联系方式" }} | {{ patient?.age ? patient.age + '岁' : '未知' }} | {{ patient?.source || "常规来源" }}</text>
      </view>
      <view class="ehr-summary" v-if="patient?.summary">
        <text class="label">主诉/摘要：</text>
        <text class="val">{{ patient.summary }}</text>
      </view>
      <view class="ehr-tags">
        <text v-for="tag in patient?.tags || []" :key="tag" class="pill pill--blue">{{ tag }}</text>
      </view>
    </view>

    <!-- 严谨的标签页导航 -->
    <view class="nav-tabs">
      <text v-for="tab in tabs" :key="tab.key" 
            :class="['nav-tab', activeTab === tab.key ? 'active' : '']" 
            @click="activeTab = tab.key">
        {{ tab.label }}
      </text>
    </view>

    <view class="tab-content">
      <view v-if="activeTab === 'overview'" class="section data-grid">
        <view class="data-cell card" v-for="item in overviewItems" :key="item.label">
          <text class="data-label">{{ item.label }}</text>
          <text class="data-value">{{ item.value }}</text>
        </view>
      </view>

      <view v-if="activeTab === 'period'" class="section timeline">
        <view v-for="record in menstrualRecords" :key="record.id || record.startDate" class="tl-item card">
          <view class="tl-head"><text class="date">{{ record.startDate || record.date || "记录日期" }}</text></view>
          <view class="tl-body">
            <text class="tl-row"><text class="label">痛感评级:</text> {{ record.painLevel ?? "未评估" }}</text>
            <text class="tl-row"><text class="label">症状特征:</text> {{ (record.symptoms || []).join("、") || record.notes || "无异常备注" }}</text>
          </view>
        </view>
        <view v-if="!menstrualRecords.length" class="empty card">无相关就诊记录</view>
      </view>

      <view v-if="activeTab === 'symptoms'" class="section timeline">
        <view v-for="item in symptomItems" :key="item.id || item.occurredAt" class="tl-item card">
          <view class="tl-head"><text class="date">{{ item.occurredAt || "记录时间" }}</text></view>
          <view class="tl-body">
            <text class="tl-row"><text class="label">严重程度:</text> {{ item.severity ?? "-" }}</text>
            <text class="tl-row"><text class="label">症状类别:</text> {{ (item.tags || []).join("、") || item.category || "未分类症状" }}</text>
          </view>
        </view>
        <view v-if="!symptomItems.length" class="empty card">无症状记录</view>
      </view>

      <view v-if="activeTab === 'records'" class="section timeline">
        <view v-for="item in noteItems" :key="item.id || item.createdAt" class="tl-item card">
          <view class="tl-head"><text class="date">建档人: {{ item.authorName || "系统" }}</text></view>
          <view class="tl-body">
            <text class="tl-content">{{ item.content }}</text>
          </view>
        </view>
        <view v-if="!noteItems.length" class="empty card">患者档案空白</view>
      </view>

      <view v-if="activeTab === 'chat'" class="section chat-box">
        <view v-for="(item, index) in chatItems" :key="index" :class="['chat-msg', item.role === 'assistant' ? 'sys' : 'user']">
          <text class="speaker">{{ item.role === 'assistant' ? 'AI 助理' : '医师' }}</text>
          <view class="bubble">{{ item.content }}</view>
        </view>
        <view v-if="!chatItems.length" class="empty card">无 AI 会话历史</view>
      </view>

      <view v-if="activeTab === 'actions'" class="section form-stack">
        <view class="form-card card">
          <view class="form-title">开具随访 / 通知单</view>
          <view class="form-field">
            <text class="form-label">事项标题</text>
            <input v-model="followTitle" class="input" placeholder="请输入复查/随访标题" />
          </view>
          <view class="form-field">
            <text class="form-label">计划日期</text>
            <input v-model="followDate" class="input" placeholder="YYYY-MM-DD" />
          </view>
          <view class="form-field">
            <text class="form-label">医嘱备注</text>
            <textarea v-model="followNote" class="textarea" placeholder="填写注意事项..." />
          </view>
          <button class="btn-primary" @click="submitFollowUp">下发通知单</button>
        </view>

        <view class="form-card card">
          <view class="form-title">规划治疗疗程</view>
          <view class="form-field">
            <text class="form-label">标准模板</text>
            <picker :range="templateNames" @change="selectTemplate">
              <view class="picker-box">{{ selectedTemplate?.name || "点击选择临床模板" }}</view>
            </picker>
          </view>
          <view class="form-field">
            <text class="form-label">启动日期</text>
            <input v-model="treatmentDate" class="input" placeholder="YYYY-MM-DD" />
          </view>
          <view class="form-field">
            <text class="form-label">个性化方案说明</text>
            <textarea v-model="treatmentNote" class="textarea" placeholder="在此补充特例处理说明..." />
          </view>
          <button class="btn-secondary" @click="submitTreatment">确认创建</button>
        </view>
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
  { key: "overview", label: "基本总览" },
  { key: "period", label: "经期" },
  { key: "symptoms", label: "症状指征" },
  { key: "records", label: "临床档案" },
  { key: "chat", label: "AI 记录" },
  { key: "actions", label: "工作台签发" },
];

const templateNames = computed(() => templates.value.map((item) => item.name));
const menstrualRecords = computed(() => detail.value?.menstrual?.records || detail.value?.menstrual?.items || []);
const symptomItems = computed(() => detail.value?.symptoms?.items || detail.value?.symptoms?.records || []);
const noteItems = computed(() => detail.value?.records?.records || detail.value?.records?.items || []);
const chatItems = computed(() => detail.value?.aiChat?.messages || []);

const overviewItems = computed(() => [
  { label: "就诊状态", value: patient.value?.revisitStatus || "正常" },
  { label: "经期管理", value: `${menstrualRecords.value.length} 篇` },
  { label: "症状追溯", value: `${symptomItems.value.length} 条` },
  { label: "档案卷宗", value: `${noteItems.value.length} 份` },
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
  uni.showToast({ title: "单据已下发", icon: "success" });
}

async function submitTreatment() {
  if (!patientId.value || !selectedTemplate.value || !treatmentDate.value) {
    uni.showToast({ title: "必须指定临床模板", icon: "none" });
    return;
  }
  await createTreatment({
    patientId: patientId.value,
    templateId: selectedTemplate.value.id,
    startDate: treatmentDate.value,
    notes: treatmentNote.value,
    periodNotApplicable: true,
  });
  uni.showToast({ title: "疗程已立项", icon: "success" });
}
</script>

<style lang="scss" scoped>
.ehr-header {
  padding: 30rpx;
  border-top: 8rpx solid #0f766e;
}

.ehr-main {
  margin-bottom: 16rpx;
}

.ehr-name {
  font-size: 40rpx;
  font-weight: 800;
  color: #1e293b;
  margin-right: 20rpx;
}

.ehr-meta {
  font-size: 26rpx;
  color: #64748b;
}

.ehr-summary {
  background: #f1f5f9;
  padding: 16rpx;
  border-radius: 8rpx;
  font-size: 26rpx;
  margin-bottom: 20rpx;
}
.ehr-summary .label { font-weight: 600; color: #475569; }
.ehr-summary .val { color: #1e293b; }

.ehr-tags {
  display: flex;
  gap: 12rpx;
  flex-wrap: wrap;
}

.nav-tabs {
  display: flex;
  overflow-x: auto;
  background: #fff;
  border-radius: 8rpx;
  border: 1rpx solid #e2e8f0;
  margin-bottom: 24rpx;
}

.nav-tab {
  padding: 20rpx 30rpx;
  font-size: 28rpx;
  font-weight: 600;
  color: #64748b;
  white-space: nowrap;
  border-bottom: 4rpx solid transparent;
}

.nav-tab.active {
  color: #0f766e;
  border-bottom-color: #0f766e;
  background: #f0fdfa;
}

.data-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16rpx;
}

.data-cell {
  padding: 24rpx;
  display: flex;
  flex-direction: column;
}
.data-label { color: #64748b; font-size: 24rpx; margin-bottom: 8rpx; }
.data-value { color: #1e293b; font-weight: 700; font-size: 32rpx; }

.timeline {
  display: flex;
  flex-direction: column;
  gap: 16rpx;
}

.tl-item {
  padding: 0;
  overflow: hidden;
}

.tl-head {
  background: #f8fafc;
  padding: 16rpx 24rpx;
  border-bottom: 1rpx solid #e2e8f0;
  font-weight: 600;
  color: #334155;
  font-size: 26rpx;
}

.tl-body {
  padding: 24rpx;
  display: flex;
  flex-direction: column;
  gap: 12rpx;
}

.tl-row { font-size: 26rpx; color: #1e293b; }
.tl-row .label { color: #94a3b8; margin-right: 8rpx; }
.tl-content { font-size: 28rpx; color: #334155; line-height: 1.6; }

.chat-box {
  display: flex;
  flex-direction: column;
  gap: 24rpx;
}

.chat-msg {
  display: flex;
  flex-direction: column;
  max-width: 85%;
}

.chat-msg.sys {
  align-self: flex-start;
}
.chat-msg.user {
  align-self: flex-end;
  align-items: flex-end;
}

.speaker {
  font-size: 22rpx;
  color: #94a3b8;
  margin-bottom: 4rpx;
}

.bubble {
  padding: 20rpx 24rpx;
  border-radius: 12rpx;
  font-size: 26rpx;
  color: #1e293b;
  box-shadow: 0 2rpx 4rpx rgba(0,0,0,0.05);
}

.chat-msg.sys .bubble {
  background: #ffffff;
  border: 1rpx solid #e2e8f0;
  border-top-left-radius: 4rpx;
}

.chat-msg.user .bubble {
  background: #dff7f2;
  border: 1rpx solid #bcece1;
  border-top-right-radius: 4rpx;
}

.form-stack {
  display: flex;
  flex-direction: column;
  gap: 24rpx;
}

.form-card {
  padding: 30rpx;
}

.form-title {
  font-size: 32rpx;
  font-weight: 700;
  color: #0f766e;
  margin-bottom: 24rpx;
  border-left: 6rpx solid #0f766e;
  padding-left: 12rpx;
}

.picker-box {
  height: 80rpx;
  display: flex;
  align-items: center;
  padding: 0 20rpx;
  border: 1rpx solid #e2e8f0;
  border-radius: 8rpx;
  background: #f8fafc;
  color: #1e293b;
}

.empty {
  padding: 60rpx;
  text-align: center;
  color: #94a3b8;
  font-size: 28rpx;
}
</style>
