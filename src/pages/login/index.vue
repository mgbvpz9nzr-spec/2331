<template>
  <view class="login-page">
    <view class="login-header">
      <text class="brand-text">QingSongYu Clinic System</text>
      <text class="system-title">医疗工作台</text>
      <text class="system-subtitle">专业版 v1.0</text>
    </view>

    <view class="login-panel card">
      <view class="panel-title">系统登录</view>
      <view class="form-field">
        <text class="form-label">医师账号</text>
        <input v-model.trim="phone" class="input" type="number" placeholder="请输入手机号" />
      </view>
      <view class="form-field">
        <text class="form-label">验证密码</text>
        <input v-model="password" class="input" password placeholder="请输入通行密码" />
      </view>
      
      <button class="btn-primary login-btn" :loading="userStore.isLoggingIn" @click="submit">
        登 录
      </button>
      
      <view v-if="error" class="error-msg">
        <text class="icon">!</text> {{ error }}
      </view>
    </view>
    
    <view class="footer-info">
      <text>门店协作 · 安全合规</text>
    </view>
  </view>
</template>

<script setup lang="ts">
import { ref } from "vue";
import { onShow } from "@dcloudio/uni-app";
import { useUserStore } from "@/stores/useUserStore";

const userStore = useUserStore();
const phone = ref("");
const password = ref("");
const error = ref("");

onShow(async () => {
  await userStore.restoreSession();
  if (userStore.isLoggedIn) {
    uni.switchTab({ url: "/pages/workbench/index" });
  }
});

async function submit() {
  error.value = "";
  if (!phone.value || !password.value) {
    error.value = "信息填写不完整";
    return;
  }
  try {
    await userStore.login(phone.value, password.value);
    uni.switchTab({ url: "/pages/workbench/index" });
  } catch (e: any) {
    error.value = e.message || "身份验证失败";
  }
}
</script>

<style lang="scss" scoped>
.login-page {
  min-height: 100vh;
  padding: 120rpx 40rpx;
  background-color: #f1f5f9;
  background-image: radial-gradient(#cbd5e1 1px, transparent 1px);
  background-size: 40rpx 40rpx;
  display: flex;
  flex-direction: column;
}

.login-header {
  margin-bottom: 60rpx;
}

.brand-text {
  color: #0f766e;
  font-size: 24rpx;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 2rpx;
  margin-bottom: 8rpx;
  display: block;
}

.system-title {
  color: #1e293b;
  font-size: 56rpx;
  font-weight: 800;
  display: block;
  margin-bottom: 12rpx;
}

.system-subtitle {
  color: #64748b;
  font-size: 28rpx;
}

.login-panel {
  padding: 40rpx;
  background: #ffffff;
  border-top: 8rpx solid #0f766e;
}

.panel-title {
  font-size: 36rpx;
  font-weight: 700;
  margin-bottom: 40rpx;
  color: #1e293b;
}

.login-btn {
  margin-top: 20rpx;
  height: 88rpx;
  font-size: 32rpx;
}

.error-msg {
  margin-top: 24rpx;
  padding: 16rpx;
  background: #fef2f2;
  border: 1rpx solid #f87171;
  border-radius: 8rpx;
  color: #dc2626;
  font-size: 26rpx;
  display: flex;
  align-items: center;
  gap: 12rpx;
}

.footer-info {
  margin-top: auto;
  text-align: center;
  color: #94a3b8;
  font-size: 24rpx;
}
</style>
