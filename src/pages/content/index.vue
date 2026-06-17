<template>
  <view class="page">
    <view class="topbar">
      <view>
        <text class="topbar__title">模板运营</text>
        <text class="topbar__sub">健康科普、营销推送、活动内容</text>
      </view>
      <text class="pill">{{ templates.length }} 模板</text>
    </view>

    <view class="content-tabs">
      <button :class="['content-tab', tab === 'marketing' ? 'content-tab--active' : '']" @click="tab = 'marketing'">营销推送</button>
      <button :class="['content-tab', tab === 'articles' ? 'content-tab--active' : '']" @click="tab = 'articles'">健康科普</button>
      <button :class="['content-tab', tab === 'own' ? 'content-tab--active' : '']" @click="tab = 'own'">已采用</button>
    </view>

    <view class="template-list">
      <view v-for="item in visibleItems" :key="item.id" class="template-card card">
        <view>
          <text class="template-title">{{ item.title }}</text>
          <text class="muted">{{ item.subtitle || item.type || item.status || "模板内容" }}</text>
        </view>
        <text class="template-body">{{ item.introText || item.bodyText || item.summary || "可在网页端查看完整内容" }}</text>
        <button v-if="tab === 'marketing'" class="btn-secondary" @click="adopt(item.id)">采用模板</button>
      </view>
      <view v-if="!visibleItems.length" class="empty card">暂无内容</view>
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
  uni.showToast({ title: "已采用", icon: "success" });
  await load();
}
</script>

<style lang="scss" scoped>
.content-tabs {
  display: flex;
  gap: 12rpx;
  margin-bottom: 22rpx;
}

.content-tab {
  flex: 1;
  min-height: 72rpx;
  background: #fff;
  color: #697586;
  font-size: 24rpx;
  font-weight: 900;
}

.content-tab--active {
  background: #0f766e;
  color: #fff;
}

.template-list {
  display: grid;
  gap: 18rpx;
}

.template-card {
  display: grid;
  gap: 16rpx;
  padding: 26rpx;
}

.template-title {
  display: block;
  color: #17202a;
  font-size: 30rpx;
  font-weight: 900;
}

.template-body {
  display: -webkit-box;
  overflow: hidden;
  color: #344054;
  font-size: 25rpx;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 3;
}

.empty {
  padding: 46rpx;
  color: #697586;
  text-align: center;
}
</style>
