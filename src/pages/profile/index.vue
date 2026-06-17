<template>
  <view class="page">
    <view class="topbar">
      <view>
        <text class="topbar__title">工作站设置</text>
      </view>
    </view>

    <!-- 医师证件卡片风格 -->
    <view class="profile-badge card">
      <view class="pb-left">
        <view class="pb-avatar">{{ userStore.displayName.slice(0, 1) }}</view>
      </view>
      <view class="pb-main">
        <text class="pb-name">{{ userStore.displayName }}</text>
        <text class="pb-role">{{ userStore.roleLabel }}</text>
        <text class="pb-clinic">所属机构 ID: {{ userStore.user?.clinicId || "未分配" }}</text>
      </view>
      <view class="pb-stamp">Certified</view>
    </view>

    <view class="settings-list card">
      <view class="sl-item">
        <text class="sl-label">系统权限级别</text>
        <text class="sl-val">{{ userStore.user?.role || "标准授权" }}</text>
      </view>
      <view class="sl-item">
        <text class="sl-label">系统版本</text>
        <text class="sl-val">v1.0 (Professional)</text>
      </view>
    </view>

    <view class="action-zone">
      <button class="btn-logout" @click="logout">安全注销</button>
    </view>
  </view>
</template>

<script setup lang="ts">
import { onShow } from "@dcloudio/uni-app";
import { useUserStore } from "@/stores/useUserStore";

const userStore = useUserStore();

onShow(async () => {
  await userStore.restoreSession();
  if (!userStore.isLoggedIn) uni.reLaunch({ url: "/pages/login/index" });
});

async function logout() {
  await userStore.doLogout();
  uni.reLaunch({ url: "/pages/login/index" });
}
</script>

<style lang="scss" scoped>
.profile-badge {
  display: flex;
  align-items: stretch;
  padding: 40rpx 30rpx;
  background: linear-gradient(to right bottom, #ffffff, #f0fdfa);
  border-left: 12rpx solid #0f766e;
  position: relative;
  overflow: hidden;
}

.pb-left {
  margin-right: 30rpx;
}

.pb-avatar {
  width: 120rpx;
  height: 120rpx;
  background: #0f766e;
  color: #fff;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 48rpx;
  font-weight: 800;
  border-radius: 12rpx;
  box-shadow: 0 4rpx 12rpx rgba(15, 118, 110, 0.2);
}

.pb-main {
  display: flex;
  flex-direction: column;
  justify-content: center;
  z-index: 1;
}

.pb-name {
  font-size: 40rpx;
  font-weight: 800;
  color: #1e293b;
  margin-bottom: 8rpx;
}

.pb-role {
  font-size: 26rpx;
  color: #0f766e;
  font-weight: 600;
  margin-bottom: 4rpx;
}

.pb-clinic {
  font-size: 24rpx;
  color: #64748b;
}

.pb-stamp {
  position: absolute;
  right: -20rpx;
  bottom: -20rpx;
  font-size: 64rpx;
  font-weight: 900;
  color: rgba(15, 118, 110, 0.05);
  transform: rotate(-15deg);
  text-transform: uppercase;
  letter-spacing: 4rpx;
}

.settings-list {
  padding: 0 30rpx;
}

.sl-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 30rpx 0;
  border-bottom: 1rpx solid #e2e8f0;
}

.sl-item:last-child {
  border-bottom: none;
}

.sl-label {
  font-size: 28rpx;
  color: #334155;
  font-weight: 600;
}

.sl-val {
  font-size: 28rpx;
  color: #64748b;
}

.action-zone {
  margin-top: 60rpx;
}

.btn-logout {
  background: #fff;
  border: 1rpx solid #fecaca;
  color: #dc2626;
  font-weight: 700;
  height: 88rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 8rpx;
}
</style>
