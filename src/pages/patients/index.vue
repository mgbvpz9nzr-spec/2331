<template>
  <view class="page">
    <view class="topbar">
      <view>
        <text class="topbar__title">患者查看</text>
        <text class="topbar__sub">患者详情内处理随访、疗程和通知</text>
      </view>
      <text class="pill">{{ patients.length }} 人</text>
    </view>

    <view class="search card">
      <input v-model.trim="query" class="search-input" placeholder="搜索姓名、手机号、来源" confirm-type="search" @confirm="reload" />
      <button class="search-btn" @click="reload">搜索</button>
    </view>

    <view class="patient-list">
      <view v-for="patient in patients" :key="patient.id" class="patient-card card" @click="openPatient(patient.id)">
        <view class="patient-main">
          <view class="avatar">{{ patient.name.slice(0, 1) }}</view>
          <view>
            <text class="patient-name">{{ patient.name }}</text>
            <text class="muted">{{ patient.phone || "未留手机号" }} · {{ patient.age || "-" }} 岁</text>
          </view>
        </view>
        <view class="patient-tags">
          <text v-for="tag in (patient.tags || []).slice(0, 3)" :key="tag" class="pill pill--blue">{{ tag }}</text>
          <text v-if="patient.revisitStatus" class="pill pill--amber">{{ patient.revisitStatus }}</text>
        </view>
      </view>
      <view v-if="error" class="state-card card">
        <text class="state-title">患者加载失败</text>
        <text class="muted">{{ error }}</text>
        <button class="btn-secondary" @click="reload">重新加载</button>
      </view>
      <view v-else-if="loading && !patients.length" class="state-card card">
        <text class="state-title">正在加载患者</text>
        <text class="muted">请稍候</text>
      </view>
      <view v-if="!error && !loading && !patients.length" class="empty card">暂无患者</view>
    </view>
  </view>
</template>

<script setup lang="ts">
import { ref } from "vue";
import { onShow, onPullDownRefresh } from "@dcloudio/uni-app";
import { getPatients, type Patient } from "@/api/clinic";
import { useUserStore } from "@/stores/useUserStore";

const userStore = useUserStore();
const patients = ref<Patient[]>([]);
const query = ref("");
const loading = ref(false);
const error = ref("");

onShow(async () => {
  await userStore.restoreSession();
  if (!userStore.isLoggedIn) {
    uni.reLaunch({ url: "/pages/login/index" });
    return;
  }
  if (!patients.value.length) await reload();
});

onPullDownRefresh(async () => {
  await reload();
  uni.stopPullDownRefresh();
});

async function reload() {
  loading.value = true;
  error.value = "";
  try {
    patients.value = await getPatients(query.value);
  } catch (e: any) {
    error.value = e.message || "请检查医生账号权限和 API 地址";
  } finally {
    loading.value = false;
  }
}

function openPatient(id: string) {
  uni.navigateTo({ url: `/pages/patient-detail/index?id=${id}` });
}
</script>

<style lang="scss" scoped>
.search {
  display: flex;
  align-items: center;
  gap: 12rpx;
  padding: 14rpx;
}

.search-input {
  min-height: 72rpx;
  flex: 1;
  padding: 0 16rpx;
}

.search-btn {
  min-width: 116rpx;
  min-height: 68rpx;
  background: #0f766e;
  color: #fff;
  font-size: 24rpx;
  font-weight: 800;
}

.patient-list {
  display: grid;
  gap: 18rpx;
  margin-top: 22rpx;
}

.patient-card {
  padding: 26rpx;
}

.patient-main {
  display: flex;
  align-items: center;
  gap: 18rpx;
}

.avatar {
  display: grid;
  width: 76rpx;
  height: 76rpx;
  place-items: center;
  border-radius: 24rpx;
  background: #dff7f2;
  color: #0f766e;
  font-weight: 900;
}

.patient-name {
  display: block;
  color: #17202a;
  font-size: 30rpx;
  font-weight: 900;
}

.patient-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 10rpx;
  margin-top: 18rpx;
}

.empty {
  padding: 48rpx;
  color: #697586;
  text-align: center;
}

.state-card {
  display: grid;
  gap: 16rpx;
  padding: 28rpx;
}

.state-title {
  color: #17202a;
  font-size: 30rpx;
  font-weight: 900;
}
</style>
