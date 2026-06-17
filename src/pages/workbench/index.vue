<template>
  <view class="page">
    <view class="topbar">
      <view>
        <text class="topbar__title">{{ dashboard?.clinic?.name || "医生工作台" }}</text>
        <text class="topbar__sub">{{ today }} · {{ userStore.roleLabel }}</text>
      </view>
      <text class="pill">{{ unread }} 未读</text>
    </view>

    <view class="summary-grid">
      <view class="summary-card card" v-for="item in stats" :key="item.label">
        <text>{{ item.label }}</text>
        <strong>{{ item.value }}</strong>
      </view>
    </view>

    <view v-if="error" class="state-card card">
      <text class="state-title">内容加载失败</text>
      <text class="muted">{{ error }}</text>
      <button class="btn-secondary" @click="reload">重新加载</button>
    </view>

    <view v-else-if="loading && !dashboard" class="state-card card">
      <text class="state-title">正在加载工作台</text>
      <text class="muted">正在同步门店患者、预约和疗程数据</text>
    </view>

    <view class="section">
      <view class="section-title">
        <text>今日队列</text>
        <text class="muted" @click="reload">刷新</text>
      </view>
      <view class="day-card card">
        <view v-for="item in todayItems" :key="item.id" class="queue-row" @click="goPatient(item.patientId)">
          <view>
            <text class="queue-title">{{ item.title }}</text>
            <text class="muted">{{ item.sub }}</text>
          </view>
          <text :class="['pill', item.hot ? 'pill--amber' : '']">{{ item.status }}</text>
        </view>
        <view v-if="!todayItems.length" class="empty">暂无需要立即处理的事项</view>
      </view>
    </view>

    <view class="section">
      <view class="section-title">
        <text>快捷入口</text>
      </view>
      <view class="quick-grid">
        <button class="quick-card card" @click="goPatients">患者查看</button>
        <button class="quick-card card" @click="goAi">AI治疗方案</button>
        <button class="quick-card card" @click="goContent">模板运营</button>
        <button class="quick-card card" @click="goMessages">消息通知</button>
      </view>
    </view>
  </view>
</template>

<script setup lang="ts">
import { computed, ref } from "vue";
import { onShow } from "@dcloudio/uni-app";
import { getDashboard, getMessages, getTreatments, type Dashboard, type Treatment } from "@/api/clinic";
import { useUserStore } from "@/stores/useUserStore";

const userStore = useUserStore();
const dashboard = ref<Dashboard | null>(null);
const treatments = ref<Treatment[]>([]);
const unread = ref(0);
const loading = ref(false);
const error = ref("");

const today = new Date().toISOString().slice(5, 10);

const stats = computed(() => {
  const metrics = dashboard.value?.metrics ?? {};
  return [
    { label: "患者", value: dashboard.value?.patients?.length ?? 0 },
    { label: "今日预约", value: metrics.appointmentsToday ?? dashboard.value?.appointments?.length ?? 0 },
    { label: "待随访", value: metrics.pendingFollowUps ?? 0 },
    { label: "疗程中", value: treatments.value.filter((item) => ["ACTIVE", "NEEDS_ATTENTION"].includes(item.status)).length },
  ];
});

const todayItems = computed(() => {
  const appointments = (dashboard.value?.appointments ?? []).slice(0, 4).map((item: any) => ({
    id: `a-${item.id}`,
    title: item.patientName || item.patient?.name || "预约患者",
    sub: item.scheduledAt ? `预约 ${String(item.scheduledAt).slice(0, 16)}` : "待确认预约",
    status: item.status === "PENDING" ? "待确认" : "预约",
    patientId: item.patientId,
    hot: item.status === "PENDING",
  }));
  const followUps = (dashboard.value?.followUps ?? [])
    .filter((item: any) => item.status === "PENDING")
    .slice(0, 4)
    .map((item: any) => ({
      id: `f-${item.id}`,
      title: item.patientName || "随访患者",
      sub: item.title || item.note || "待随访",
      status: "随访",
      patientId: item.patientId,
      hot: true,
    }));
  const treatmentRows = treatments.value
    .filter((item: any) => item.status === "NEEDS_ATTENTION" || item.feedbacks?.length)
    .slice(0, 4)
    .map((item: any) => ({
      id: `t-${item.id}`,
      title: item.patient?.name || "疗程反馈",
      sub: item.name,
      status: "需处理",
      patientId: item.patient?.id,
      hot: true,
    }));
  return [...treatmentRows, ...followUps, ...appointments].slice(0, 6);
});

onShow(async () => {
  await userStore.restoreSession();
  if (!userStore.isLoggedIn) {
    uni.reLaunch({ url: "/pages/login/index" });
    return;
  }
  await reload();
});

async function reload() {
  if (loading.value) return;
  loading.value = true;
  error.value = "";
  try {
    const [dash, treatmentData, msg] = await Promise.all([
      getDashboard(),
      getTreatments().catch(() => ({ treatments: [], templates: [] })),
      getMessages().catch(() => ({ unread: 0 })),
    ]);
    dashboard.value = dash;
    treatments.value = treatmentData.treatments || [];
    unread.value = msg.unread ?? 0;
  } catch (e: any) {
    error.value = e.message || "请检查医生账号权限和 API 地址";
  } finally {
    loading.value = false;
  }
}

function goPatients() {
  uni.switchTab({ url: "/pages/patients/index" });
}

function goAi() {
  uni.switchTab({ url: "/pages/ai/index" });
}

function goContent() {
  uni.switchTab({ url: "/pages/content/index" });
}

function goMessages() {
  uni.switchTab({ url: "/pages/messages/index" });
}

function goPatient(patientId?: string) {
  if (!patientId) return goPatients();
  uni.navigateTo({ url: `/pages/patient-detail/index?id=${patientId}` });
}
</script>

<style lang="scss" scoped>
.summary-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 16rpx;
}

.summary-card {
  padding: 26rpx;
}

.summary-card text,
.summary-card strong {
  display: block;
}

.summary-card text {
  color: #697586;
  font-size: 24rpx;
}

.summary-card strong {
  margin-top: 10rpx;
  color: #17202a;
  font-size: 42rpx;
  line-height: 1;
}

.day-card {
  overflow: hidden;
}

.queue-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20rpx;
  padding: 26rpx;
  border-bottom: 1rpx solid rgba(15, 118, 110, 0.08);
}

.queue-row:last-child {
  border-bottom: 0;
}

.queue-title {
  display: block;
  margin-bottom: 4rpx;
  color: #17202a;
  font-size: 28rpx;
  font-weight: 800;
}

.quick-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 16rpx;
}

.quick-card {
  min-height: 116rpx;
  color: #0f766e;
  font-weight: 900;
}

.empty {
  padding: 42rpx;
  color: #697586;
  text-align: center;
}

.state-card {
  display: grid;
  gap: 16rpx;
  margin-top: 22rpx;
  padding: 28rpx;
}

.state-title {
  color: #17202a;
  font-size: 30rpx;
  font-weight: 900;
}
</style>
