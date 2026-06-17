<template>
  <view class="page">
    <view class="topbar">
      <view>
        <text class="topbar__title">我的</text>
        <text class="topbar__sub">账号与门店信息</text>
      </view>
    </view>

    <view class="profile card">
      <view class="avatar">{{ userStore.displayName.slice(0, 1) }}</view>
      <view>
        <text class="name">{{ userStore.displayName }}</text>
        <text class="muted">{{ userStore.roleLabel }}</text>
      </view>
    </view>

    <view class="section list">
      <view class="row card">
        <text>账号角色</text>
        <text class="muted">{{ userStore.user?.role || "-" }}</text>
      </view>
      <view class="row card">
        <text>门店 ID</text>
        <text class="muted">{{ userStore.user?.clinicId || "-" }}</text>
      </view>
    </view>

    <button class="logout" @click="logout">退出登录</button>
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
.profile {
  display: flex;
  align-items: center;
  gap: 22rpx;
  padding: 30rpx;
}

.avatar {
  display: grid;
  width: 88rpx;
  height: 88rpx;
  place-items: center;
  border-radius: 28rpx;
  background: #0f766e;
  color: #fff;
  font-size: 34rpx;
  font-weight: 900;
}

.name {
  display: block;
  color: #17202a;
  font-size: 34rpx;
  font-weight: 900;
}

.list {
  display: grid;
  gap: 14rpx;
}

.row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 26rpx;
}

.logout {
  width: 100%;
  margin-top: 32rpx;
  min-height: 82rpx;
  background: #fff1f2;
  color: #dc2626;
  font-weight: 900;
}
</style>
