<template>
  <view class="page">
    <view class="topbar">
      <view>
        <text class="topbar__title">规范文书库</text>
        <text class="topbar__sub">临床科普宣教与合规宣发材料</text>
      </view>
    </view>

    <!-- 严谨分类 -->
    <view class="doc-tabs card">
      <view :class="['dt-item', tab === 'marketing' ? 'active' : '']" @click="tab = 'marketing'">院内宣发</view>
      <view :class="['dt-item', tab === 'articles' ? 'active' : '']" @click="tab = 'articles'">患教科普</view>
      <view :class="['dt-item', tab === 'own' ? 'active' : '']" @click="tab = 'own'">已启用档案</view>
    </view>

    <view class="doc-list">
      <view v-for="item in visibleItems" :key="item.id" class="doc-card card">
        <view class="dc-head">
          <text class="dc-title">{{ item.title }}</text>
          <text class="pill pill--blue">{{ item.type || item.status || "规范文书" }}</text>
        </view>
        
        <view class="dc-body">
          <text class="dc-subtitle">类目: {{ item.subtitle || "默认通用" }}</text>
          <text class="dc-content">{{ item.introText || item.bodyText || item.summary || "[内容正文由于加密或格式原因不在前台显示，请查阅源文件]" }}</text>
        </view>
        
        <view class="dc-action" v-if="tab === 'marketing'">
          <button class="btn-primary btn-sm" @click="adopt(item.id)">+ 下发启用该模板</button>
        </view>
      </view>
      
      <view v-if="!visibleItems.length" class="empty-state card">暂无收录文书</view>
    </view>
  </view>
</template>

<script setup lang="ts">
import { computed, ref } from "vue";
import { onShow, onPullDownRefresh } from "@dcloudio/uni-app";
import { adoptMarketingPost, getArticles, getMarketingPosts } from "@/api/clinic";

const tab = ref<"marketing" | "articles" | "own">("marketing");
const marketingTemplates = ref<any[]>([]);
const ownMarketing = ref<any[]>([]);
const articleItems = ref<any[]>([]);

const templates = computed(() => [...marketingTemplates.value, ...articleItems.value]);
const visibleItems = computed(() => {
  if (tab.value === "articles") return articleItems.value;
  if (tab.value === "own") return ownMarketing.value;
  return marketingTemplates.value;
});

onShow(load);
onPullDownRefresh(async () => {
  await load();
  uni.stopPullDownRefresh();
});

async function load() {
  const [marketing, articles] = await Promise.all([getMarketingPosts(), getArticles()]);
  marketingTemplates.value = marketing.templates || [];
  ownMarketing.value = marketing.own || [];
  articleItems.value = articles.templates || articles.articles || articles.own || [];
}

async function adopt(id: string) {
  await adoptMarketingPost(id);
  uni.showToast({ title: "已加入个人启用库", icon: "success" });
  await load();
}
</script>

<style lang="scss" scoped>
.doc-tabs {
  display: flex;
  background: #f1f5f9;
  padding: 8rpx;
  gap: 8rpx;
  margin-bottom: 24rpx;
}

.dt-item {
  flex: 1;
  text-align: center;
  padding: 16rpx 0;
  font-size: 28rpx;
  font-weight: 600;
  color: #64748b;
  border-radius: 8rpx;
}

.dt-item.active {
  background: #fff;
  color: #0f766e;
  box-shadow: 0 2rpx 8rpx rgba(0,0,0,0.05);
}

.doc-list {
  display: flex;
  flex-direction: column;
  gap: 16rpx;
}

.doc-card {
  padding: 30rpx;
  display: flex;
  flex-direction: column;
  gap: 16rpx;
}

.dc-head {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  border-bottom: 1rpx solid #e2e8f0;
  padding-bottom: 16rpx;
}

.dc-title {
  font-size: 32rpx;
  font-weight: 700;
  color: #1e293b;
  max-width: 75%;
}

.dc-body {
  background: #f8fafc;
  padding: 20rpx;
  border-radius: 8rpx;
}

.dc-subtitle {
  font-size: 24rpx;
  color: #64748b;
  font-weight: 600;
  display: block;
  margin-bottom: 8rpx;
}

.dc-content {
  font-size: 26rpx;
  color: #475569;
  line-height: 1.6;
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 3;
  overflow: hidden;
}

.dc-action {
  margin-top: 8rpx;
}

.btn-sm {
  height: 64rpx;
  font-size: 26rpx;
}

.empty-state {
  padding: 60rpx;
  text-align: center;
  color: #94a3b8;
  font-size: 28rpx;
}
</style>
