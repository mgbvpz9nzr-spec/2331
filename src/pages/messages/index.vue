<template>
  <view class="page">
    <view class="topbar">
      <view>
        <text class="topbar__title">工作台消息</text>
      </view>
    </view>

    <view class="msg-filters card">
      <view :class="['mf-item', filterMode === 'all' ? 'active' : '']" @click="filterMode = 'all'">全部消息</view>
      <view :class="['mf-item', filterMode === 'unread' ? 'active' : '']" @click="filterMode = 'unread'">
        未处理
        <text v-if="unread > 0" class="badge">{{ unread }}</text>
      </view>
    </view>

    <view v-if="error" class="empty-state card">
      <text class="es-icon">!</text>
      <text class="es-text">{{ error }}</text>
      <button class="btn-secondary retry-btn" @click="load">重新加载</button>
    </view>

    <view v-else-if="loading && !messages.length" class="empty-state card">
      <text class="es-icon">...</text>
      <text class="es-text">消息同步中...</text>
    </view>

    <view v-else class="msg-list">
      <view
        v-for="item in filteredMessages"
        :key="item.id"
        :class="['msg-card', 'card', !item.read ? 'unread' : '']"
        @click="markRead(item)"
      >
        <view v-if="!item.read" class="mc-flag"></view>
        <view class="mc-content">
          <view class="mc-header">
            <text class="mc-title">{{ item.title }}</text>
            <text class="mc-date">{{ formatDate(item.createdAt) }}</text>
          </view>
          <text class="mc-body">{{ item.content }}</text>
        </view>
      </view>

      <view v-if="!filteredMessages.length" class="empty-state card">
        <text class="es-icon">i</text>
        <text class="es-text">暂无此类消息</text>
      </view>
    </view>
  </view>
</template>

<script setup lang="ts">
import { computed, ref } from "vue";
import { onPullDownRefresh, onShow } from "@dcloudio/uni-app";
import { getMessages, readMessage, type MessageItem } from "@/api/clinic";
import { useUserStore } from "@/stores/useUserStore";

const userStore = useUserStore();
const messages = ref<MessageItem[]>([]);
const unread = ref(0);
const filterMode = ref<"all" | "unread">("all");
const loading = ref(false);
const error = ref("");

const filteredMessages = computed(() => {
  if (filterMode.value === "unread") {
    return messages.value.filter((item) => !item.read);
  }
  return messages.value;
});

onShow(async () => {
  await userStore.restoreSession();
  if (!userStore.isLoggedIn) {
    uni.reLaunch({ url: "/pages/login/index" });
    return;
  }
  await load();
});

onPullDownRefresh(async () => {
  await load();
  uni.stopPullDownRefresh();
});

async function load() {
  if (loading.value) return;
  loading.value = true;
  error.value = "";
  try {
    const data = await getMessages();
    messages.value = data.messages || [];
    unread.value = data.unread || 0;
  } catch (e: any) {
    error.value = e?.message || "消息加载失败，请检查网络和登录状态";
  } finally {
    loading.value = false;
  }
}

async function markRead(item: MessageItem) {
  if (item.read) return;
  try {
    await readMessage(item.id);
    item.read = true;
    unread.value = Math.max(0, unread.value - 1);
  } catch (e: any) {
    uni.showToast({ title: e?.message || "标记失败", icon: "none" });
  }
}

function formatDate(value?: string) {
  if (!value) return "";
  return String(value).slice(0, 16);
}
</script>

<style lang="scss" scoped>
.msg-filters {
  display: flex;
  background: #f1f5f9;
  padding: 8rpx;
  gap: 8rpx;
  margin-bottom: 24rpx;
}

.mf-item {
  flex: 1;
  text-align: center;
  padding: 16rpx 0;
  font-size: 28rpx;
  font-weight: 600;
  color: #64748b;
  border-radius: 8rpx;
  position: relative;
}

.mf-item.active {
  background: #fff;
  color: #0f766e;
  box-shadow: 0 2rpx 8rpx rgba(0, 0, 0, 0.05);
}

.badge {
  background: #ef4444;
  color: #fff;
  font-size: 20rpx;
  padding: 2rpx 10rpx;
  border-radius: 20rpx;
  position: relative;
  top: -2rpx;
  margin-left: 4rpx;
}

.msg-list {
  display: flex;
  flex-direction: column;
  gap: 16rpx;
}

.msg-card {
  padding: 0;
  display: flex;
  overflow: hidden;
  position: relative;
}

.mc-flag {
  width: 8rpx;
  background: #0f766e;
  flex-shrink: 0;
}

.mc-content {
  padding: 24rpx;
  flex: 1;
}

.msg-card.unread .mc-content {
  background: #f0fdfa;
}

.mc-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 16rpx;
  margin-bottom: 12rpx;
}

.mc-title {
  font-weight: 700;
  color: #1e293b;
  font-size: 30rpx;
}

.msg-card.unread .mc-title {
  color: #0f766e;
}

.mc-date {
  font-size: 24rpx;
  color: #94a3b8;
  flex-shrink: 0;
}

.mc-body {
  font-size: 28rpx;
  color: #475569;
  line-height: 1.5;
  display: block;
}

.empty-state {
  padding: 60rpx;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 16rpx;
  text-align: center;
}

.es-icon {
  font-size: 64rpx;
}

.es-text {
  color: #94a3b8;
  font-size: 28rpx;
}

.retry-btn {
  margin-top: 12rpx;
}
</style>
