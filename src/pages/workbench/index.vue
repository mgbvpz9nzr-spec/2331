<template>
  <view class="page">
    <view class="topbar">
      <view>
        <text class="topbar__title">{{ dashboard?.clinic?.name || "门店工作台" }}</text>
        <text class="topbar__sub">医师: {{ userStore.displayName || '未命名' }} | 职级: {{ userStore.roleLabel }} | {{ today }}</text>
      </view>
    </view>

    <!-- 重构为严谨的四宫格看板 -->
    <view class="dashboard-grid">
      <view class="metric-card card" v-for="(item, index) in stats" :key="item.label">
        <view class="metric-head">
          <text class="metric-label">{{ item.label }}</text>
          <text class="metric-icon" :class="`icon-${index}`"></text>
        </view>
        <text class="metric-value">{{ item.value }}</text>
      </view>
    </view>

    <!-- 快捷功能 -->
    <view class="action-bar card">
      <view class="action-item" @click="goPatients">
        <text class="action-icon">👥</text>
        <text>患者档案</text>
      </view>
      <view class="action-item" @click="goAi">
        <text class="action-icon">🤖</text>
        <text>AI 辅助</text>
      </view>
      <view class="action-item" @click="goContent">
        <text class="action-icon">📄</text>
        <text>文书运营</text>
      </view>
      <view class="action-item" @click="goMessages">
        <view style="position:relative">
          <text class="action-icon">🔔</text>
          <text v-if="unread" class="badge">{{ unread }}</text>
        </view>
        <text>系统消息</text>
      </view>
    </view>

    <view v-if="error" class="state-panel error card">
      <text class="title">加载异常</text>
      <text class="desc">{{ error }}</text>
      <button class="btn-secondary sm" @click="reload">重试</button>
    </view>
    <view v-else-if="loading && !dashboard" class="state-panel loading card">
      <text class="title">数据同步中...</text>
    </view>

    <!-- 工作队列重构为类似日程表的 UI -->
    <view class="section">
      <view class="section-title">
        <text>今日工作队列</text>
        <text class="refresh-link" @click="reload">↻ 刷新</text>
      </view>
      <view class="queue-container card">
        <view v-for="(item, index) in todayItems" :key="item.id" class="queue-item" @click="goPatient(item.patientId)">
          <view class="queue-time-col">
            <text class="index-num">{{ index + 1 }}</text>
          </view>
          <view class="queue-main-col">
            <view class="queue-header">
              <text class="queue-title">{{ item.title }}</text>
              <text :class="['pill', item.hot ? 'pill--red' : 'pill--primary']">{{ item.status }}</text>
            </view>
            <text class="queue-sub">{{ item.sub }}</text>
          </view>
        </view>
        <view v-if="!todayItems.length" class="empty-state">
          当前无紧急处理事项
        </view>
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
    { label: "建档患者", value: dashboard.value?.patients?.length ?? 0 },
    { label: "今日预约", value: metrics.appointmentsToday ?? dashboard.value?.appointments?.length ?? 0 },
    { label: "待随访", value: metrics.pendingFollowUps ?? 0 },
    { label: "跟进疗程", value: treatments.value.filter((item) => ["ACTIVE", "NEEDS_ATTENTION"].includes(item.status)).length },
  ];
});

const todayItems = computed(() => {
  const appointments = (dashboard.value?.appointments ?? []).slice(0, 4).map((item: any) => ({
    id: `a-${item.id}`,
    title: item.patientName || item.patient?.name || "预约患者",
    sub: item.scheduledAt ? `预约时间: ${String(item.scheduledAt).slice(0, 16)}` : "待确认预约",
    status: item.status === "PENDING" ? "待确认" : "已预约",
    patientId: item.patientId,
    hot: item.status === "PENDING",
  }));
  const followUps = (dashboard.value?.followUps ?? [])
    .filter((item: any) => item.status === "PENDING")
    .slice(0, 4)
    .map((item: any) => ({
      id: `f-${item.id}`,
      title: item.patientName || "随访患者",
      sub: item.title || item.note || "待随访事项",
      status: "复查随访",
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
      status: "需关注",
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
    error.value = e.message || "权限验证失败或网络异常";
  } finally {
    loading.value = false;
  }
}

function goPatients() { uni.switchTab({ url: "/pages/patients/index" }); }
function goAi() { uni.switchTab({ url: "/pages/ai/index" }); }
function goContent() { uni.switchTab({ url: "/pages/content/index" }); }
function goMessages() { uni.switchTab({ url: "/pages/messages/index" }); }
function goPatient(patientId?: string) {
  if (!patientId) return goPatients();
  uni.navigateTo({ url: `/pages/patient-detail/index?id=${patientId}` });
}
</script>

<style lang="scss" scoped>
.dashboard-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 20rpx;
}

.metric-card {
  padding: 24rpx;
  display: flex;
  flex-direction: column;
}

.metric-head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12rpx;
}

.metric-label {
  color: #64748b;
  font-size: 26rpx;
  font-weight: 600;
}

.metric-value {
  color: #0f766e;
  font-size: 48rpx;
  font-weight: 800;
  line-height: 1.2;
}

.action-bar {
  display: flex;
  justify-content: space-between;
  padding: 30rpx 20rpx;
  margin-top: 24rpx;
}

.action-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12rpx;
  flex: 1;
  color: #334155;
  font-size: 24rpx;
  font-weight: 600;
}

.action-icon {
  font-size: 48rpx;
  background: #f1f5f9;
  width: 80rpx;
  height: 80rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 12rpx;
}

.badge {
  position: absolute;
  top: -10rpx;
  right: -10rpx;
  background: #ef4444;
  color: #fff;
  font-size: 20rpx;
  padding: 2rpx 10rpx;
  border-radius: 99rpx;
  font-weight: bold;
}

.refresh-link {
  color: #0f766e;
  font-size: 26rpx;
  font-weight: normal;
}

.queue-container {
  padding: 0;
}

.queue-item {
  display: flex;
  padding: 24rpx;
  border-bottom: 1rpx solid #e2e8f0;
}

.queue-item:last-child {
  border-bottom: none;
}

.queue-time-col {
  width: 60rpx;
  display: flex;
  justify-content: center;
}

.index-num {
  background: #f1f5f9;
  color: #64748b;
  width: 44rpx;
  height: 44rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 8rpx;
  font-size: 24rpx;
  font-weight: bold;
}

.queue-main-col {
  flex: 1;
}

.queue-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 8rpx;
}

.queue-title {
  font-size: 30rpx;
  font-weight: 700;
  color: #1e293b;
}

.queue-sub {
  font-size: 26rpx;
  color: #64748b;
}

.empty-state {
  padding: 60rpx;
  text-align: center;
  color: #94a3b8;
  font-size: 28rpx;
}

.state-panel {
  padding: 30rpx;
  text-align: center;
  margin-top: 24rpx;
}
.state-panel.error { background: #fef2f2; border-color: #fecaca; }
.state-panel .title { display: block; font-weight: bold; color: #1e293b; margin-bottom: 8rpx; }
.state-panel .desc { display: block; font-size: 26rpx; color: #64748b; margin-bottom: 20rpx; }
</style>
