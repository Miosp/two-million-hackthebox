<script setup lang="ts">
defineProps<{ src: string; url?: string; caption?: string; fit?: 'cover' | 'contain' }>()
</script>

<template>
  <figure class="shot">
    <div class="bar">
      <span class="dot" /><span class="dot" /><span class="dot" />
      <span v-if="url" class="url">{{ url }}</span>
    </div>
    <img :src="src" :alt="caption ?? ''" :style="{ objectFit: fit ?? 'cover' }" />
    <figcaption v-if="caption">{{ caption }}</figcaption>
  </figure>
</template>

<style scoped>
.shot { margin: 0; display: flex; flex-direction: column; }
.bar {
  display: flex;
  align-items: center;
  gap: 8px;
  background: var(--bg-2);
  border: 1px solid var(--grid);
  border-bottom: none;
  border-radius: 6px 6px 0 0;
  padding: 10px 14px;
}
.dot { width: 11px; height: 11px; border-radius: 50%; background: var(--grid); flex: none; }
.url {
  margin-left: 12px;
  font-size: 20px;
  color: var(--dim);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
.shot img {
  width: 100%;
  display: block;
  border: 1px solid var(--grid);
  border-radius: 0 0 6px 6px;
  background: var(--bg-2);
}
.shot figcaption { font-size: 20px; color: var(--dim); margin-top: 12px; text-align: center; }
</style>
