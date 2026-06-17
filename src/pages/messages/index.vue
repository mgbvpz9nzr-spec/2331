<template>
  <view class="page">
    <view class="topbar">
      <view>
        <text class="topbar__title">消息</text>
        <text class="topbar__sub">患者提醒、系统通知和疗程反馈</text>
      </view>
      <text class="pill">{{ unread }} 未读</text>
    </view>

    <view class="message-list">
      <view v-for="item in messages" :key="item.id" :class="['message-card', 'card', !item.read ? 'message-card--unread' : '']" @click="markRead(item)">
        <view class="message-head">
          <text class="message-title">{{ item.title }}</text>
          <text v-if="!item.read" class="dot"></text>
        </view>
        <text class="message-content">{{ item.content }}</text>
        <text class="muted">{{ String(item.createdAt || "").slice(0, 16) }}</text>
      </view>
      <view v-if="!messages.length" class="empty card">暂无消息</view>
    </view>
  </view>
</template>

<script setup lang="ts">
import { ref } from "vue";
import { onShow, onPullDownRefresh } from "@dcloudio/uni-app";
import { getMessages, readMessage, type MessageItem } from "@/api/clinic";

const messages = ref<MessageItem[]>([]);
const unread = ref(0);

onShow(load);
onPullDownRefresh(async () => {
  await load();
  uni.stopPullDownRefresh();
});

async function load() {
  const data = await getMessages();
  messages.value = data.messages || [];
  unread.value = data.unread || 0;
}

async function markRead(item: MessageItem) {
  if (item.read) return;
  await readMessage(item.id);
  item.read = true;
  unread.value = Math.max(0, unread.value - 1);
}
</script>

<style lang="scss" scoped>
.message-list {
  display: grid;
  gap: 16rpx;
}

.message-card {
  padding: 26rpx;
}

.message-card--unread {
  border-color: rgba(15, 118, 110, 0.35);
}

.message-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16rpx;
}

.message-title {
  color: #17202a;
  font-size: 30rpx;
  font-weight: 900;
}

.dot {
  width: 16rpx;
  height: 16rpx;
  border-radius: 50%;
  background: #0f766e;
}

.message-content {
  display: block;
  margin: 12rpx 0;
  color: #344054;
  font-size: 25rpx;
}

.empty {
  padding: 46rpx;
  color: #697586;
  text-align: center;
}
</style>
