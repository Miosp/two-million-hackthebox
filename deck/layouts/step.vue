<script setup lang="ts">
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'
const { $frontmatter } = useSlideContext()
const at = computed(() => Number($frontmatter?.at ?? 0))
const step = computed(() => $frontmatter?.step ?? '')
const title = computed(() => $frontmatter?.title ?? '')
const tag = computed(() => $frontmatter?.tag ?? '')
</script>

<template>
  <div class="slidev-layout step-layout">
    <div class="chrome"><span class="host">2million.htb</span> &nbsp;·&nbsp; <SlideCurrentNo/>/<SlidesTotal/></div>
    <UidRail :at="at" />
    <div class="step-body">
      <header class="step-head">
        <div class="step-no">{{ step }}</div>
        <div class="step-titles">
          <h2>{{ title }}</h2>
          <div v-if="tag" class="step-tag dim">{{ tag }}</div>
        </div>
      </header>
      <div class="step-content">
        <slot />
      </div>
    </div>
  </div>
</template>

<style scoped>
.step-layout {
  display: flex;
  gap: 48px;
  height: 100%;
  padding: 0 64px 0 48px;
}
.step-body {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  padding: 72px 0 56px;
}
.step-head { display: flex; align-items: baseline; gap: 24px; margin-bottom: 28px; }
.step-no {
  font-size: 84px;
  font-weight: 800;
  color: var(--green);
  line-height: 0.9;
}
.step-titles h2 { font-size: 46px; }
.step-tag { font-size: 22px; margin-top: 6px; letter-spacing: 0.04em; }
.step-content { flex: 1; min-width: 0; }
</style>
