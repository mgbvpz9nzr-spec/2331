<template>
  <view class="page">
    <view class="topbar">
      <view>
        <text class="topbar__title">档案中心</text>
        <text class="topbar__sub">共登记 {{ patients.length }} 名患者</text>
      </view>
    </view>

    <!-- 搜索与筛选工具栏重构 -->
    <view class="tool-bar card">
      <view class="search-box">
        <text class="search-icon">🔍</text>
        <input v-model.trim="query" class="search-input" placeholder="输入姓名/手机号/门诊号" confirm-type="search" @confirm="reload" />
        <button class="search-btn" @click="reload">检索</button>
      </view>
      <view class="filter-box">
        <picker :range="filterOptions" @change="onFilterChange">
          <view class="filter-picker">
            <text>分类：{{ currentFilter }}</text>
            <text class="arrow">▼</text>
          </view>
        </picker>
      </view>
    </view>

    <!-- 患者列表，类表格呈现 -->
    <view class="patient-list">
      <view v-for="patient in displayedPatients" :key="patient.id" class="patient-card card" @click="openPatient(patient.id)">
        <view class="pc-header">
          <view class="pc-basic">
            <text class="pc-name">{{ patient.name }}</text>
            <text class="pc-gender">{{ patient.age ? patient.age + '岁' : '年龄未知' }}</text>
          </view>
          <text v-if="patient.revisitStatus" class="pill pill--amber">{{ patient.revisitStatus }}</text>
        </view>
        
        <view class="pc-info">
          <view class="info-row">
            <text class="label">联系方式:</text>
            <text class="value">{{ patient.phone || "未录入" }}</text>
          </view>
          <view class="info-row">
            <text class="label">建档来源:</text>
            <text class="value">{{ patient.source || "常规门诊" }}</text>
          </view>
        </view>

        <view class="pc-tags" v-if="patient.tags?.length">
          <text v-for="tag in patient.tags.slice(0, 4)" :key="tag" class="pc-tag">#{{ tag }}</text>
        </view>
      </view>
      
      <view v-if="error" class="sys-state card">
        <text class="state-icon">⚠️</text>
        <text class="state-title">数据加载异常</text>
        <text class="muted">{{ error }}</text>
        <button class="btn-secondary" @click="reload">重新加载</button>
      </view>
      <view v-else-if="loading && !patients.length" class="sys-state card">
        <text class="state-icon">⏳</text>
        <text class="state-title">拉取病历数据中...</text>
      </view>
      <view v-if="!error && !loading && !displayedPatients.length" class="sys-state card">
        <text class="state-icon">📭</text>
        <text class="state-title">未匹配到患者记录</text>
      </view>
    </view>
  </view>
</template>

<script setup lang="ts">
import { ref, computed } from "vue";
import { onShow, onPullDownRefresh } from "@dcloudio/uni-app";
import { getPatients, type Patient } from "@/api/clinic";
import { useUserStore } from "@/stores/useUserStore";

const userStore = useUserStore();
const patients = ref<Patient[]>([]);
const query = ref("");
const loading = ref(false);
const error = ref("");

// 扩展：纯前端分类过滤功能（不改变API）
const filterOptions = ["全部", "待复诊", "高风险", "随访中"];
const currentFilter = ref("全部");

const displayedPatients = computed(() => {
  if (currentFilter.value === "全部") return patients.value;
  return patients.value.filter(p => {
    // 根据实际情况映射状态，这里仅做示例逻辑
    if (currentFilter.value === "待复诊") return p.revisitStatus?.includes("复诊") || p.revisitStatus?.includes("待");
    if (currentFilter.value === "高风险") return p.tags?.includes("高风险");
    return p.revisitStatus === currentFilter.value;
  });
});

function onFilterChange(e: any) {
  currentFilter.value = filterOptions[e.detail.value];
}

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
.tool-bar {
  padding: 20rpx;
  display: flex;
  flex-direction: column;
  gap: 16rpx;
}

.search-box {
  display: flex;
  align-items: center;
  background: #f1f5f9;
  border-radius: 8rpx;
  padding: 8rpx;
  border: 1rpx solid #e2e8f0;
}

.search-icon {
  margin-left: 12rpx;
  font-size: 28rpx;
}

.search-input {
  flex: 1;
  height: 60rpx;
  min-height: 60rpx;
  padding: 0 16rpx;
  background: transparent;
  border: none;
}

.search-btn {
  background: #0f766e;
  color: #fff;
  font-size: 26rpx;
  height: 64rpx;
  line-height: 64rpx;
  border-radius: 6rpx;
  padding: 0 32rpx;
}

.filter-box {
  border-top: 1rpx solid #e2e8f0;
  padding-top: 16rpx;
}

.filter-picker {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 26rpx;
  color: #475569;
  background: #f8fafc;
  padding: 12rpx 20rpx;
  border-radius: 6rpx;
  border: 1rpx solid #e2e8f0;
}

.arrow { font-size: 20rpx; color: #94a3b8; }

.patient-list {
  display: flex;
  flex-direction: column;
  gap: 16rpx;
}

.patient-card {
  padding: 24rpx;
  display: flex;
  flex-direction: column;
  gap: 16rpx;
  border-left: 6rpx solid #0f766e; // 左侧标记线
}

.pc-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
}

.pc-basic {
  display: flex;
  align-items: baseline;
  gap: 12rpx;
}

.pc-name {
  font-size: 34rpx;
  font-weight: 800;
  color: #1e293b;
}

.pc-gender {
  font-size: 26rpx;
  color: #64748b;
}

.pc-info {
  background: #f8fafc;
  padding: 16rpx;
  border-radius: 8rpx;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12rpx;
}

.info-row {
  display: flex;
  gap: 8rpx;
  font-size: 24rpx;
}

.info-row .label { color: #94a3b8; }
.info-row .value { color: #334155; font-weight: 600; }

.pc-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 12rpx;
  margin-top: 4rpx;
}

.pc-tag {
  font-size: 22rpx;
  color: #0284c7;
  background: transparent;
  font-weight: 600;
}

.sys-state {
  padding: 60rpx;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16rpx;
  text-align: center;
}

.state-icon { font-size: 64rpx; }
.state-title { font-weight: 700; color: #334155; }
</style>
