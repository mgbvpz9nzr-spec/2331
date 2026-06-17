<template>
  <view class="page">
    <view class="topbar">
      <view>
        <text class="topbar__title">AI 医生助手</text>
        <text class="topbar__sub">治疗方案与医学问答集中处理</text>
      </view>
      <text class="pill">{{ mergedAttachments.length }}/6 资料</text>
    </view>

    <view class="mode card">
      <button :class="['mode-btn', mode === 'plan' ? 'mode-btn--active' : '']" @click="mode = 'plan'">治疗方案</button>
      <button :class="['mode-btn', mode === 'qa' ? 'mode-btn--active' : '']" @click="mode = 'qa'">医学问答</button>
    </view>

    <view class="hero card">
      <view>
        <text class="hero__title">{{ mode === "plan" ? "生成 1-3 套治疗方案" : "结合图片与报告进行问答" }}</text>
        <text class="hero__sub">
          {{ mode === "plan" ? "先选患者，再补充病情和资料，系统会生成多套可审核方案。" : "输入问题后，可附加宫颈图片、PDF 报告和可选患者上下文。" }}
        </text>
      </view>
    </view>

    <view class="section">
      <view class="section-title">
        <text>患者上下文</text>
        <text v-if="selectedPatient" class="muted action-link" @click="clearPatient">清空</text>
      </view>
      <view class="context-card card">
        <picker :range="patientNames" @change="selectPatient">
          <view class="picker-line">{{ selectedPatient ? `${selectedPatient.name} · ${selectedPatient.phone || "未留手机号"}` : "选择患者（问答可选，治疗方案必选）" }}</view>
        </picker>
        <text v-if="selectedPatient?.summary" class="context-summary">{{ selectedPatient.summary }}</text>
      </view>
    </view>

    <view class="section">
      <view class="section-title">
        <text>{{ mode === "plan" ? "病情补充" : "医学问题" }}</text>
      </view>
      <view class="composer card">
        <textarea
          v-if="mode === 'plan'"
          v-model="planInput"
          class="textarea"
          placeholder="输入病情、报告摘要、医生关注点。"
        />
        <textarea
          v-else
          v-model="question"
          class="textarea"
          placeholder="输入医学问题，例如上传这份报告后更适合哪种复查路径？"
        />
      </view>
    </view>

    <view class="section">
      <view class="section-title">
        <text>资料上传与历史文件</text>
      </view>
      <view class="source-card card">
        <view class="source-actions">
          <button class="btn-secondary source-btn" :disabled="loading || mergedAttachments.length >= MAX_ATTACHMENTS" @click="chooseLocalImages">本地图片</button>
          <button class="btn-secondary source-btn" :disabled="loading || mergedAttachments.length >= MAX_ATTACHMENTS" @click="chooseLocalReports">本地报告单</button>
        </view>

        <view v-if="mergedAttachments.length" class="chip-list">
          <view v-for="item in localAttachments" :key="item.url" class="chip">
            <view>
              <text class="chip__title">{{ item.name }}</text>
              <text class="chip__sub">本地上传 · {{ fileTypeLabel(item.type) }}</text>
            </view>
            <text class="chip__remove" @click="removeLocalAttachment(item.url)">移除</text>
          </view>
          <view
            v-for="item in historyFiles.filter((file) => selectedHistoryUrls.includes(file.url))"
            :key="item.id"
            class="chip"
          >
            <view>
              <text class="chip__title">{{ item.name }}</text>
              <text class="chip__sub">{{ authorRoleLabel(item.authorRole) }} · {{ fileTypeLabel(item.type) }}</text>
            </view>
            <text class="chip__remove" @click="toggleHistoryFile(item)">移除</text>
          </view>
        </view>

        <view class="history-box">
          <view class="history-box__head">
            <text class="history-box__title">历史文件直接选择</text>
            <text class="muted">{{ selectedPatient ? "自动识别患者与医生记录中的图片/PDF" : "先选患者后可直接勾选历史文件" }}</text>
          </view>
          <view v-if="selectedPatient && historyLoading" class="state-inline">正在读取历史文件...</view>
          <view v-else-if="selectedPatient && historyFiles.length" class="history-list">
            <view
              v-for="item in historyFiles"
              :key="item.id"
              :class="['history-item', selectedHistoryUrls.includes(item.url) ? 'history-item--active' : '']"
              @click="toggleHistoryFile(item)"
            >
              <view class="history-item__row">
                <text class="history-item__name">{{ item.name }}</text>
                <text class="pill pill--blue">{{ authorRoleLabel(item.authorRole) }}</text>
              </view>
              <text class="history-item__meta">{{ fileTypeLabel(item.type) }} · {{ formatDate(item.createdAt) }} · {{ item.authorName || "未知记录人" }}</text>
              <text v-if="item.content" class="history-item__desc">{{ item.content }}</text>
            </view>
          </view>
          <view v-else class="state-inline">{{ selectedPatient ? "暂无可直接选择的历史图片或报告单" : "未选择患者" }}</view>
        </view>
      </view>
    </view>

    <view class="section">
      <button class="btn-primary action-btn" :loading="loading" @click="mode === 'plan' ? submitPlan() : submitQa()">
        {{ mode === "plan" ? "生成 1-3 套治疗方案" : "开始医学问答" }}
      </button>
    </view>

    <view v-if="mode === 'plan' && planResult" class="section">
      <view class="result-card card">
        <text class="result-title">治疗方案草稿</text>
        <text class="result-summary">{{ planResult.summary }}</text>

        <view v-if="planResult.assessment?.length" class="result-block">
          <text class="result-block__title">评估重点</text>
          <text v-for="(item, index) in planResult.assessment" :key="`assessment-${index}`" class="result-line">• {{ item }}</text>
        </view>

        <view v-if="planResult.planOptions?.length" class="option-stack">
          <view v-for="(option, index) in planResult.planOptions" :key="`${option.title}-${index}`" class="option-card">
            <view class="option-card__head">
              <view>
                <text class="option-card__title">{{ option.title }}</text>
                <text class="option-card__fit">{{ option.suitableFor }}</text>
              </view>
              <text class="pill">{{ index + 1 }}/{{ planResult.planOptions.length }}</text>
            </view>
            <text class="option-card__summary">{{ option.summary }}</text>
            <view class="option-card__section">
              <text class="option-card__label">核心建议</text>
              <text
                v-for="(recommendation, recommendationIndex) in option.treatmentRecommendations || []"
                :key="`${option.title}-recommendation-${recommendationIndex}`"
                class="result-line"
              >
                {{ recommendation.title }}：{{ recommendation.detail }}
              </text>
            </view>
            <view v-if="option.followUpPlan?.length" class="option-card__section">
              <text class="option-card__label">复查随访</text>
              <text v-for="(item, itemIndex) in option.followUpPlan" :key="`${option.title}-follow-${itemIndex}`" class="result-line">• {{ item }}</text>
            </view>
            <view v-if="option.cautions?.length" class="option-card__section">
              <text class="option-card__label">注意事项</text>
              <text v-for="(item, itemIndex) in option.cautions" :key="`${option.title}-warn-${itemIndex}`" class="result-line result-line--warn">• {{ item }}</text>
            </view>
          </view>
        </view>

        <view v-if="planResult.missingInformation?.length" class="result-block">
          <text class="result-block__title">仍需补充</text>
          <text v-for="(item, index) in planResult.missingInformation" :key="`missing-${index}`" class="result-line">• {{ item }}</text>
        </view>

        <view v-if="planResult.redFlags?.length" class="result-block">
          <text class="result-block__title">红旗风险</text>
          <text v-for="(item, index) in planResult.redFlags" :key="`red-${index}`" class="result-line result-line--warn">• {{ item }}</text>
        </view>
      </view>
    </view>

    <view v-if="mode === 'qa' && answer" class="section">
      <view class="result-card card">
        <view class="result-card__head">
          <text class="result-title">问答结果</text>
          <text class="pill">{{ qaCitationCount }} 条内部依据</text>
        </view>
        <text class="result-summary">{{ answer }}</text>
      </view>
    </view>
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

type UploadedAttachment = { url: string; name: string; type: string; size: number };

const MAX_ATTACHMENTS = 6;

const mode = ref<"plan" | "qa">("plan");
const patients = ref<Patient[]>([]);
const selectedPatient = ref<Patient | null>(null);
const planInput = ref("");
const question = ref("");
const answer = ref("");
const loading = ref(false);
const historyLoading = ref(false);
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
  if (!patients.value.length) patients.value = await getPatients();
});

function fileTypeLabel(type?: string) {
  if (!type) return "文件";
  if (type.startsWith("image/")) return "图片";
  if (type === "application/pdf") return "PDF 报告";
  return type;
}

function authorRoleLabel(role?: string) {
  return role === "PATIENT" ? "患者记录" : "医生记录";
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
  } catch (error: any) {
    historyFiles.value = [];
    selectedHistoryUrls.value = [];
    uni.showToast({ title: error?.message || "历史文件读取失败", icon: "none" });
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
    uni.showToast({ title: `最多选择 ${MAX_ATTACHMENTS} 份资料`, icon: "none" });
    return;
  }
  uni.chooseImage({
    count: Math.min(3, remain),
    success: async (result: any) => {
      try {
        for (const path of result.tempFilePaths || []) {
          localAttachments.value.push(await uploadFile(path));
        }
      } catch (error: any) {
        uni.showToast({ title: error?.message || "图片上传失败", icon: "none" });
      }
    },
  });
}

function chooseLocalReports() {
  const remain = remainingSlots();
  if (remain <= 0) {
    uni.showToast({ title: `最多选择 ${MAX_ATTACHMENTS} 份资料`, icon: "none" });
    return;
  }
  const chooser = (uni as any).chooseMessageFile;
  if (typeof chooser !== "function") {
    uni.showToast({ title: "当前环境不支持选择报告文件", icon: "none" });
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
          if (!filePath) continue;
          localAttachments.value.push(await uploadFile(filePath, file.name));
        }
      } catch (error: any) {
        uni.showToast({ title: error?.message || "报告上传失败", icon: "none" });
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
    uni.showToast({ title: `最多选择 ${MAX_ATTACHMENTS} 份资料`, icon: "none" });
    return;
  }
  selectedHistoryUrls.value = [...selectedHistoryUrls.value, item.url];
}

async function submitPlan() {
  if (!selectedPatient.value) {
    uni.showToast({ title: "治疗方案需要先选择患者", icon: "none" });
    return;
  }
  if (!planInput.value.trim() && !mergedAttachments.value.length) {
    uni.showToast({ title: "请填写病情或添加资料", icon: "none" });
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
  } catch (error: any) {
    uni.showToast({ title: error?.message || "方案生成失败", icon: "none" });
  } finally {
    loading.value = false;
  }
}

async function submitQa() {
  if (!question.value.trim()) {
    uni.showToast({ title: "请输入医学问题", icon: "none" });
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
  } catch (error: any) {
    uni.showToast({ title: error?.message || "问答失败", icon: "none" });
  } finally {
    loading.value = false;
  }
}
</script>

<style lang="scss" scoped>
.mode {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 10rpx;
  padding: 10rpx;
}

.mode-btn {
  min-height: 72rpx;
  color: #697586;
  font-weight: 900;
}

.mode-btn--active {
  background: #0f766e;
  color: #fff;
}

.hero,
.context-card,
.composer,
.source-card,
.result-card {
  padding: 24rpx;
}

.hero__title,
.result-title,
.section-title text:first-child,
.history-box__title {
  color: #17202a;
  font-size: 30rpx;
  font-weight: 900;
}

.hero__sub,
.context-summary,
.chip__sub,
.history-item__meta,
.history-item__desc,
.result-summary,
.result-line,
.option-card__fit,
.option-card__summary,
.state-inline {
  color: #697586;
  font-size: 24rpx;
  white-space: pre-wrap;
}

.hero {
  display: grid;
  gap: 10rpx;
  margin-top: 18rpx;
}

.section {
  margin-top: 22rpx;
}

.section-title {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 12rpx;
}

.action-link {
  font-size: 24rpx;
}

.picker-line {
  min-height: 84rpx;
  border: 1rpx solid rgba(15, 118, 110, 0.1);
  border-radius: 20rpx;
  background: #fbfcfd;
  padding: 22rpx;
  color: #17202a;
}

.textarea {
  width: 100%;
  min-height: 180rpx;
  padding: 18rpx 20rpx;
  border-radius: 20rpx;
  background: #f8fbfb;
  color: #17202a;
  font-size: 26rpx;
}

.source-card,
.history-box,
.option-stack,
.result-block {
  display: grid;
  gap: 14rpx;
}

.source-actions {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 12rpx;
}

.source-btn,
.action-btn {
  min-height: 84rpx;
}

.chip-list,
.history-list {
  display: grid;
  gap: 12rpx;
}

.chip,
.history-item,
.option-card {
  display: grid;
  gap: 8rpx;
  padding: 18rpx 20rpx;
  border-radius: 18rpx;
  background: #f8fbfb;
}

.chip {
  grid-template-columns: minmax(0, 1fr) auto;
  align-items: center;
  gap: 16rpx;
}

.chip__title,
.history-item__name,
.option-card__title,
.result-block__title,
.option-card__label {
  color: #17202a;
  font-weight: 800;
}

.chip__remove {
  color: #b42318;
  font-size: 24rpx;
}

.history-item--active {
  outline: 2rpx solid rgba(15, 118, 110, 0.22);
  background: #eef8f6;
}

.history-item__row,
.option-card__head,
.result-card__head {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 14rpx;
}

.option-stack {
  margin-top: 6rpx;
}

.option-card__section {
  display: grid;
  gap: 8rpx;
}

.result-summary {
  margin-top: 10rpx;
  color: #344054;
  line-height: 1.8;
}

.result-line {
  line-height: 1.7;
}

.result-line--warn {
  color: #b42318;
}
</style>
