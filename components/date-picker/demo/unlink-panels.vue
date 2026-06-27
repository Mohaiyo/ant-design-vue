<docs>
---
order: 20
version: 4.0
title:
  zh-CN: 解除面板联动
  en-US: Unlink Panels
---

## zh-CN

开启 `unlinkPanels` 后，当选中开始日期后自动切换到结束日期面板时，面板视图不会跳转到结束日期所在的月份，而是保持在开始日期的视图。这在需要选择跨月日期范围但希望保持当前视图稳定时很有用。

## en-US

When `unlinkPanels` is enabled, after selecting the start date and auto-switching to the end date panel, the panel view will not jump to the end date's month; it stays at the start date's view. This is useful when selecting cross-month date ranges and you want to keep the current view stable.

</docs>

<template>
  <a-space direction="vertical" :size="12">
    <a-range-picker v-model:value="value1" :unlink-panels="true" />
  </a-space>
</template>
<script lang="ts" setup>
import { ref } from 'vue';
import type { Dayjs } from 'dayjs';
type RangeValue = [Dayjs, Dayjs];
const value1 = ref<RangeValue>();
</script>
