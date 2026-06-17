<template>
  <view class="page">
    <view class="topbar">
      <view>
        <text class="topbar__title">AI 智能辅助系统</text>
        <text class="topbar__sub">知识库与病案分析引擎</text>
      </view>
      <text class="pill pill--primary">已挂载资料 {{ mergedAttachments.length }}/6</text>
    </view>

    <view v-if="pageError" class="section">
      <view class="card state-card">
        <text class="state-title">页面加载异常</text>
        <text class="state-desc">{{ pageError }}</text>
        <button class="btn-secondary" @click="bootstrap">重新加载</button>
      </view>
    </view>

    <template v-else>
      <view class="mode-switch card">
        <view class="ms-inner">
          <view :class="['ms-item', mode === 'plan' ? 'active' : '']" @click="mode = 'plan'">方案推演</view>
          <view :class="['ms-item', mode === 'qa' ? 'active' : '']" @click="mode = 'qa'">循证问答</view>
        </view>
      </view>

      <view class="section">
        <view class="section-title">
          <text>病案上下文关联</text>
          <text v-if="selectedPatient" class="action-btn-text" @click="clearPatient">断开关联</text>
        </view>
        <view class="form-wrapper card">
          <picker :range="patientNames" @change="selectPatient">
            <view class="patient-selector">
              <text class="ps-label">当前挂载:</text>
              <text class="ps-value">
                {{ selectedPatient ? `${selectedPatient.name} [ID:${selectedPatient.id.slice(-4)}]` : "未关联(点击选择)" }}
              </text>
            </view>
          </picker>
          <view v-if="selectedPatient?.summary" class="patient-digest">
            <text class="digest-title">病案摘要:</text>
            <text>{{ selectedPatient.summary }}</text>
          </view>
        </view>
      </view>

      <view class="section">
        <view class="section-title">
          <text>{{ mode === "plan" ? "临床指征补充" : "临床提问" }}</text>
        </view>
        <view class="card">
          <textarea
            v-if="mode === 'plan'"
            v-model="planInput"
            class="textarea sys-textarea"
            placeholder="请输入详细的临床观察指征、报告关键值及关注焦点..."
          />
          <textarea
            v-else
            v-model="question"
            class="textarea sys-textarea"
            placeholder="例如：基于已传报告，该患者是否符合某项治疗指征？"
          />
        </view>
      </view>

      <view class="section">
        <view class="section-title">影像与检验报告源</view>

        <view class="upload-zone card">
          <view class="upload-droparea" @click="chooseLocalImages">
            <view class="upload-icon">+</view>
            <view class="upload-text">点击上传本地影像及报告单</view>
            <view class="upload-sub">支持 jpg / png / pdf，最多 6 份</view>
          </view>

          <button class="btn-secondary alt-upload" :disabled="loading || mergedAttachments.length >= MAX_ATTACHMENTS" @click="chooseLocalReports">
            选择 PDF 文件
          </button>

          <view v-if="mergedAttachments.length" class="attachment-list">
            <view class="al-header">已挂载附件</view>
            <view v-for="item in localAttachments" :key="item.url" class="al-item">
              <text class="al-type">本地</text>
              <text class="al-name">{{ item.name }}</text>
              <text class="al-remove" @click="removeLocalAttachment(item.url)">×</text>
            </view>
            <view
              v-for="item in historyFiles.filter((file) => selectedHistoryUrls.includes(file.url))"
              :key="item.id"
              class="al-item"
            >
              <text class="al-type">历史</text>
              <text class="al-name">{{ item.name }}</text>
              <text class="al-remove" @click="toggleHistoryFile(item)">×</text>
            </view>
          </view>

          <view class="history-vault">
            <view class="vault-header">关联历史病历附件</view>
            <view v-if="selectedPatient && historyLoading" class="vault-state">索引读取中...</view>
            <view v-else-if="selectedPatient && historyFiles.length" class="vault-grid">
              <view
                v-for="item in historyFiles"
                :key="item.id"
                :class="['vault-item', selectedHistoryUrls.includes(item.url) ? 'selected' : '']"
                @click="toggleHistoryFile(item)"
              >
                <view class="vi-top">
                  <text class="vi-ext">{{ fileTypeLabel(item.type) }}</text>
                  <text class="vi-role">{{ authorRoleLabel(item.authorRole) }}</text>
                </view>
                <text class="vi-name">{{ item.name }}</text>
                <text class="vi-date">{{ formatDate(item.createdAt) }}</text>
              </view>
            </view>
            <view v-else class="vault-state">
              {{ selectedPatient ? "暂无可提取数字附件" : "请先挂载患者病案" }}
            </view>
          </view>
        </view>
      </view>

      <view class="section safe-bottom">
        <button class="btn-primary" :loading="loading" @click="mode === 'plan' ? submitPlan() : submitQa()">
          {{ mode === "plan" ? "启动 AI 方案推演" : "向知识库提问" }}
        </button>
      </view>

      <view v-if="mode === 'plan' && planResult" class="section">
        <view class="card result-panel">
          <view class="rp-header">推演结果呈现</view>
          <text class="rp-summary">{{ planResult.summary }}</text>

          <view v-if="planResult.assessment?.length" class="rp-block">
            <view class="rp-btitle">评估基准点</view>
            <text v-for="(item, index) in planResult.assessment" :key="`assessment-${index}`" class="rp-li">- {{ item }}</text>
          </view>

          <view v-if="planResult.planOptions?.length" class="rp-options">
            <view v-for="(option, index) in planResult.planOptions" :key="`${option.title}-${index}`" class="option-box">
              <view class="ob-head">
                <text class="ob-title">方案 {{ index + 1 }}: {{ option.title }}</text>
                <text class="ob-fit">适用: {{ option.suitableFor }}</text>
              </view>
              <text class="ob-summary">{{ option.summary }}</text>

              <view class="ob-sub">
                <text class="sub-label">核心对策:</text>
                <text
                  v-for="(rec, ri) in option.treatmentRecommendations || []"
                  :key="ri"
                  class="rp-li"
                >
                  <text class="strong">{{ rec.title }}</text>: {{ rec.detail }}
                </text>
              </view>
            </view>
          </view>

          <view v-if="planResult.redFlags?.length" class="rp-block danger">
            <view class="rp-btitle">红旗预警</view>
            <text v-for="(item, index) in planResult.redFlags" :key="`red-${index}`" class="rp-li">! {{ item }}</text>
          </view>
        </view>
      </view>

      <view v-if="mode === 'qa' && answer" class="section">
        <view class="card result-panel">
          <view class="rp-header">
            <text>循证反馈</text>
            <text class="pill">{{ qaCitationCount }} 处引用</text>
          </view>
          <text class="rp-summary answer-text">{{ answer }}</text>
        </view>
      </view>
    </template>
  </view>
</template>

<script setup lang="ts">
import { computed, ref } from "vue";
import { onShow } from "@dcloudio/uni-app";
import {
  askMedicalQa,
  generateTreatmentPlan,
  getPatientRecordAttachments,
  getPatients,
  type Patient,
  type RecordAttachmentItem,
} from "@/api/clinic";
import { uploadFile } from "@/api/client";
import { useUserStore } from "@/stores/useUserStore";

type UploadedAttachment = { url: string; name: string; type: string; size: number };

const MAX_ATTACHMENTS = 6;

const userStore = useUserStore();
const mode = ref<"plan" | "qa">("plan");
const patients = ref<Patient[]>([]);
const selectedPatient = ref<Patient | null>(null);
const planInput = ref("");
const question = ref("");
const answer = ref("");
const loading = ref(false);
const historyLoading = ref(false);
const pageLoading = ref(false);
const pageError = ref("");
const localAttachments = ref<UploadedAttachment[]>([]);
const historyFiles = ref<RecordAttachmentItem[]>([]);
const selectedHistoryUrls = ref<string[]>([]);
const planResult = ref<any | null>(null);
const qaCitationCount = ref(0);

const patientNames = computed(() => patients.value.map((item) => `${item.name} ${item.phone || ""}`.trim()));
const mergedAttachments = computed<UploadedAttachment[]>(() => {
  const pickedHistory = historyFiles.value
    .filter((item) => selectedHistoryUrls.value.includes(item.url))
    .map((item) => ({ url: item.url, name: item.name, type: item.type, size: item.size }));
  const map = new Map<string, UploadedAttachment>();
  [...localAttachments.value, ...pickedHistory].forEach((item) => map.set(item.url, item));
  return Array.from(map.values()).slice(0, MAX_ATTACHMENTS);
});

onShow(async () => {
  await bootstrap();
});

async function bootstrap() {
  if (pageLoading.value) return;
  pageLoading.value = true;
  pageError.value = "";
  try {
    await userStore.restoreSession();
    if (!userStore.isLoggedIn) {
      uni.reLaunch({ url: "/pages/login/index" });
      return;
    }
    if (!patients.value.length) {
      patients.value = await getPatients();
    }
  } catch (e: any) {
    pageError.value = e?.message || "AI 页面加载失败，请检查网络和登录状态";
  } finally {
    pageLoading.value = false;
  }
}

function fileTypeLabel(type?: string) {
  if (!type) return "文件";
  if (type.startsWith("image/")) return "影像";
  if (type === "application/pdf") return "PDF";
  return type;
}

function authorRoleLabel(role?: string) {
  return role === "PATIENT" ? "自述" : "医嘱";
}

function formatDate(value?: string) {
  if (!value) return "未知时间";
  return String(value).slice(0, 10);
}

async function loadHistoryFiles(patientId: string) {
  historyLoading.value = true;
  try {
    const files = await getPatientRecordAttachments(patientId);
    historyFiles.value = files.filter((item) => item.type?.startsWith("image/") || item.type === "application/pdf");
    selectedHistoryUrls.value = selectedHistoryUrls.value.filter((url) => historyFiles.value.some((item) => item.url === url));
  } catch (e: any) {
    historyFiles.value = [];
    selectedHistoryUrls.value = [];
    uni.showToast({ title: e?.message || "提取失败", icon: "none" });
  } finally {
    historyLoading.value = false;
  }
}

async function selectPatient(event: any) {
  selectedPatient.value = patients.value[Number(event.detail.value)] || null;
  selectedHistoryUrls.value = [];
  historyFiles.value = [];
  if (selectedPatient.value) await loadHistoryFiles(selectedPatient.value.id);
}

function clearPatient() {
  selectedPatient.value = null;
  historyFiles.value = [];
  selectedHistoryUrls.value = [];
}

function remainingSlots() {
  return MAX_ATTACHMENTS - mergedAttachments.value.length;
}

async function chooseLocalImages() {
  const remain = remainingSlots();
  if (remain <= 0) {
    uni.showToast({ title: "已达到上限", icon: "none" });
    return;
  }
  uni.chooseImage({
    count: Math.min(3, remain),
    success: async (result: any) => {
      try {
        for (const path of result.tempFilePaths || []) {
          localAttachments.value.push(await uploadFile(path));
        }
      } catch (e: any) {
        uni.showToast({ title: e?.message || "上传失败", icon: "none" });
      }
    },
  });
}

function chooseLocalReports() {
  const remain = remainingSlots();
  if (remain <= 0) {
    uni.showToast({ title: "已达到上限", icon: "none" });
    return;
  }
  const chooser = (uni as any).chooseMessageFile;
  if (typeof chooser !== "function") {
    uni.showToast({ title: "当前环境不支持", icon: "none" });
    return;
  }
  chooser({
    count: Math.min(3, remain),
    type: "file",
    extension: ["pdf"],
    success: async (result: any) => {
      try {
        for (const file of result.tempFiles || []) {
          const filePath = file.path || file.tempFilePath;
          if (filePath) {
            localAttachments.value.push(await uploadFile(filePath, file.name));
          }
        }
      } catch (e: any) {
        uni.showToast({ title: e?.message || "上传失败", icon: "none" });
      }
    },
  });
}

function removeLocalAttachment(url: string) {
  localAttachments.value = localAttachments.value.filter((item) => item.url !== url);
}

function toggleHistoryFile(item: RecordAttachmentItem) {
  const active = selectedHistoryUrls.value.includes(item.url);
  if (active) {
    selectedHistoryUrls.value = selectedHistoryUrls.value.filter((url) => url !== item.url);
    return;
  }
  if (mergedAttachments.value.length >= MAX_ATTACHMENTS) {
    uni.showToast({ title: "已达到上限", icon: "none" });
    return;
  }
  selectedHistoryUrls.value = [...selectedHistoryUrls.value, item.url];
}

async function submitPlan() {
  if (!selectedPatient.value) {
    uni.showToast({ title: "请先关联患者", icon: "none" });
    return;
  }
  if (!planInput.value.trim() && !mergedAttachments.value.length) {
    uni.showToast({ title: "输入内容为空", icon: "none" });
    return;
  }
  loading.value = true;
  answer.value = "";
  planResult.value = null;
  try {
    const res = await generateTreatmentPlan({
      patientId: selectedPatient.value.id,
      inputText: planInput.value,
      attachments: mergedAttachments.value,
    });
    planResult.value = res.plan?.draft || null;
  } catch (e: any) {
    uni.showToast({ title: e?.message || "执行失败", icon: "none" });
  } finally {
    loading.value = false;
  }
}

async function submitQa() {
  if (!question.value.trim()) {
    uni.showToast({ title: "请输入问题", icon: "none" });
    return;
  }
  loading.value = true;
  answer.value = "";
  qaCitationCount.value = 0;
  planResult.value = null;
  try {
    const res = await askMedicalQa({
      question: question.value,
      patientId: selectedPatient.value?.id,
      attachments: mergedAttachments.value,
    });
    answer.value = res.answer;
    qaCitationCount.value = res.citations?.length ?? 0;
  } catch (e: any) {
    uni.showToast({ title: e?.message || "执行失败", icon: "none" });
  } finally {
    loading.value = false;
  }
}
</script>

<style lang="scss" scoped>
.mode-switch {
  padding: 10rpx;
  background: #fff;
}

.ms-inner {
  display: flex;
  background: #f1f5f9;
  border-radius: 8rpx;
  overflow: hidden;
  border: 1rpx solid #e2e8f0;
}

.ms-item {
  flex: 1;
  text-align: center;
  padding: 20rpx 0;
  font-size: 28rpx;
  font-weight: 600;
  color: #64748b;
  transition: all 0.2s;
}

.ms-item.active {
  background: #0f766e;
  color: #fff;
}

.action-btn-text {
  font-size: 24rpx;
  color: #0f766e;
  text-decoration: underline;
}

.form-wrapper {
  padding: 24rpx;
}

.patient-selector {
  background: #f8fafc;
  border: 1rpx solid #e2e8f0;
  padding: 20rpx;
  border-radius: 8rpx;
  display: flex;
  gap: 12rpx;
}

.ps-label {
  color: #64748b;
  font-size: 26rpx;
}

.ps-value {
  color: #1e293b;
  font-weight: 700;
  font-size: 28rpx;
  flex: 1;
}

.patient-digest {
  margin-top: 16rpx;
  padding: 16rpx;
  background: #fffbeb;
  border: 1rpx dashed #fcd34d;
  font-size: 24rpx;
  color: #451a03;
  border-radius: 6rpx;
}

.digest-title {
  font-weight: 700;
  margin-right: 8rpx;
}

.sys-textarea {
  border: none;
  background: #fff;
  border-radius: 12rpx;
}

.upload-zone {
  padding: 24rpx;
  display: flex;
  flex-direction: column;
  gap: 20rpx;
}

.upload-droparea {
  border: 3rpx dashed #cbd5e1;
  border-radius: 12rpx;
  background: #f8fafc;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 40rpx 20rpx;
}

.upload-icon {
  font-size: 64rpx;
  color: #94a3b8;
  margin-bottom: 12rpx;
}

.upload-text {
  font-size: 28rpx;
  font-weight: 700;
  color: #334155;
  margin-bottom: 8rpx;
}

.upload-sub {
  font-size: 22rpx;
  color: #94a3b8;
}

.alt-upload {
  height: 64rpx;
  font-size: 26rpx;
}

.attachment-list {
  background: #f0fdfa;
  border: 1rpx solid #ccfbf1;
  border-radius: 8rpx;
  padding: 16rpx;
  margin-top: 8rpx;
}

.al-header {
  font-size: 24rpx;
  font-weight: 700;
  color: #115e59;
  margin-bottom: 12rpx;
  border-bottom: 1rpx solid #ccfbf1;
  padding-bottom: 8rpx;
}

.al-item {
  display: flex;
  align-items: center;
  gap: 12rpx;
  padding: 8rpx 0;
  font-size: 24rpx;
}

.al-type {
  background: #115e59;
  color: #fff;
  padding: 2rpx 8rpx;
  border-radius: 4rpx;
  font-size: 20rpx;
}

.al-name {
  flex: 1;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  color: #334155;
}

.al-remove {
  color: #ef4444;
  font-size: 36rpx;
  font-weight: 700;
  padding: 0 12rpx;
}

.history-vault {
  margin-top: 20rpx;
  border-top: 1rpx dashed #e2e8f0;
  padding-top: 20rpx;
}

.vault-header {
  font-size: 26rpx;
  font-weight: 700;
  color: #334155;
  margin-bottom: 16rpx;
}

.vault-state {
  font-size: 24rpx;
  color: #94a3b8;
  text-align: center;
  padding: 20rpx;
}

.vault-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 12rpx;
}

.vault-item {
  border: 1rpx solid #e2e8f0;
  border-radius: 8rpx;
  padding: 16rpx;
  background: #fff;
  display: flex;
  flex-direction: column;
  gap: 8rpx;
}

.vault-item.selected {
  border-color: #0f766e;
  background: #f0fdfa;
}

.vi-top {
  display: flex;
  justify-content: space-between;
}

.vi-ext {
  background: #e2e8f0;
  font-size: 20rpx;
  padding: 2rpx 6rpx;
  border-radius: 4rpx;
  color: #475569;
}

.vi-role {
  font-size: 20rpx;
  color: #0284c7;
}

.vi-name {
  font-size: 24rpx;
  font-weight: 600;
  color: #1e293b;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.vi-date {
  font-size: 20rpx;
  color: #94a3b8;
}

.result-panel {
  padding: 30rpx;
}

.rp-header {
  font-size: 32rpx;
  font-weight: 700;
  color: #115e59;
  border-bottom: 2rpx solid #e2e8f0;
  padding-bottom: 16rpx;
  margin-bottom: 16rpx;
  display: flex;
  justify-content: space-between;
}

.rp-summary {
  font-size: 28rpx;
  color: #334155;
  line-height: 1.6;
  display: block;
  margin-bottom: 24rpx;
}

.answer-text {
  white-space: pre-wrap;
}

.rp-block {
  background: #f8fafc;
  padding: 20rpx;
  border-radius: 8rpx;
  margin-bottom: 24rpx;
}

.rp-block.danger {
  background: #fef2f2;
  border: 1rpx solid #fecaca;
}

.rp-btitle {
  font-weight: 700;
  color: #475569;
  margin-bottom: 12rpx;
  font-size: 26rpx;
}

.rp-block.danger .rp-btitle {
  color: #dc2626;
}

.rp-li {
  display: block;
  font-size: 26rpx;
  color: #334155;
  line-height: 1.5;
  margin-bottom: 8rpx;
}

.option-box {
  border: 1rpx solid #e2e8f0;
  border-radius: 8rpx;
  padding: 20rpx;
  margin-bottom: 16rpx;
}

.ob-head {
  display: flex;
  flex-direction: column;
  gap: 8rpx;
  margin-bottom: 12rpx;
  border-bottom: 1px dashed #e2e8f0;
  padding-bottom: 12rpx;
}

.ob-title {
  font-weight: 700;
  font-size: 28rpx;
  color: #0f766e;
}

.ob-fit {
  font-size: 24rpx;
  color: #64748b;
}

.ob-summary {
  font-size: 26rpx;
  color: #334155;
  display: block;
  margin-bottom: 12rpx;
}

.ob-sub {
  background: #f1f5f9;
  padding: 12rpx;
  border-radius: 6rpx;
}

.sub-label {
  font-size: 24rpx;
  font-weight: 700;
  color: #475569;
  display: block;
  margin-bottom: 8rpx;
}

.strong {
  font-weight: 700;
}

.state-card {
  padding: 40rpx;
  text-align: center;
}

.state-title {
  display: block;
  font-size: 32rpx;
  font-weight: 700;
  color: #1e293b;
  margin-bottom: 12rpx;
}

.state-desc {
  display: block;
  font-size: 26rpx;
  color: #64748b;
  margin-bottom: 20rpx;
}
</style>
