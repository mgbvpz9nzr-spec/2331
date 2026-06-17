<template>
  <view class="login-page">
    <view class="login-hero">
      <view>
        <text class="login-kicker">QingSongYu Clinic</text>
        <text class="login-title">医生移动工作台</text>
        <text class="login-sub">患者、疗程、随访和医学问答，集中处理。</text>
      </view>
      <view class="hero-badge">
        <text>今日</text>
        <strong>门店协作</strong>
      </view>
    </view>

    <view class="login-card card">
      <view class="form-field">
        <text class="form-label">手机号</text>
        <input v-model.trim="phone" class="input" type="number" placeholder="请输入医生账号手机号" />
      </view>
      <view class="form-field">
        <text class="form-label">密码</text>
        <input v-model="password" class="input" password placeholder="请输入密码" />
      </view>
      <button class="btn-primary" :loading="userStore.isLoggingIn" @click="submit">登录医生端</button>
      <text v-if="error" class="login-error">{{ error }}</text>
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
    error.value = "请填写手机号和密码";
    return;
  }
  try {
    await userStore.login(phone.value, password.value);
    uni.switchTab({ url: "/pages/workbench/index" });
  } catch (e: any) {
    error.value = e.message || "登录失败";
  }
}
</script>

<style lang="scss" scoped>
.login-page {
  min-height: 100vh;
  padding: 92rpx 32rpx 48rpx;
  background:
    radial-gradient(circle at 12% 8%, rgba(15, 118, 110, 0.16), transparent 32%),
    linear-gradient(180deg, #eef9f6 0%, #f6f8fb 48%, #ffffff 100%);
}

.login-hero {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 24rpx;
  margin-bottom: 52rpx;
}

.login-kicker,
.login-title,
.login-sub {
  display: block;
}

.login-kicker {
  color: #0f766e;
  font-size: 22rpx;
  font-weight: 900;
  letter-spacing: 0;
}

.login-title {
  margin-top: 12rpx;
  color: #17202a;
  font-size: 52rpx;
  font-weight: 900;
  line-height: 1.08;
}

.login-sub {
  max-width: 430rpx;
  margin-top: 16rpx;
  color: #697586;
  font-size: 26rpx;
}

.hero-badge {
  min-width: 150rpx;
  border: 1rpx solid rgba(15, 118, 110, 0.14);
  border-radius: 28rpx;
  background: rgba(255, 255, 255, 0.78);
  padding: 22rpx;
  box-shadow: 0 16rpx 36rpx rgba(16, 24, 40, 0.08);
}

.hero-badge text,
.hero-badge strong {
  display: block;
}

.hero-badge text {
  color: #697586;
  font-size: 22rpx;
}

.hero-badge strong {
  margin-top: 4rpx;
  color: #0f766e;
  font-size: 26rpx;
}

.login-card {
  padding: 32rpx;
}

.login-error {
  display: block;
  margin-top: 18rpx;
  color: #dc2626;
  font-size: 24rpx;
  text-align: center;
}
</style>
