<script setup lang="ts">
const props = defineProps<{ at: number }>()
// climb order, bottom (anon) → top (root)
const rungs = [
  { k: 'anon',     u: 'uid=? (unauth)' },
  { k: 'session',  u: 'demo (web)' },
  { k: 'web-admin',u: 'is_admin=1' },
  { k: 'www-data', u: 'uid=33 shell' },
  { k: 'admin',    u: 'uid=1000' },
  { k: 'root',     u: 'uid=0' },
]
function state(i: number) {
  if (i === props.at) return 'cur'
  if (i < props.at) return 'past'
  return 'future'
}
</script>

<template>
  <div class="rail">
    <div class="rail-head">PRIV</div>
    <div
      v-for="(r, i) in rungs"
      :key="r.k"
      class="rung"
      :class="state(rungs.length - 1 - i)"
    >
      <span class="bar" />
      <span class="meta">
        <span class="name">{{ rungs[rungs.length - 1 - i].k }}</span>
        <span class="uid">{{ rungs[rungs.length - 1 - i].u }}</span>
      </span>
    </div>
  </div>
</template>

<style scoped>
.rail {
  display: flex;
  flex-direction: column;
  gap: 10px;
  width: 290px;
  height: 100%;
  padding: 24px 0 24px 8px;
  border-right: 1px solid var(--grid);
}
.rail-head {
  font-size: 20px;
  letter-spacing: 0.3em;
  color: var(--dim);
  margin-bottom: 6px;
}
.rung { display: flex; align-items: center; gap: 14px; height: 54px; }
.bar {
  width: 10px;
  height: 100%;
  border-radius: 2px;
  background: var(--grid);
  flex: none;
}
.meta { display: flex; flex-direction: column; line-height: 1.15; }
.name { font-size: 24px; font-weight: 700; }
.uid { font-size: 20px; color: var(--dim); }

.rung.future .name { color: var(--dim); }
.rung.past .bar  { background: var(--green-deep); }
.rung.past .name { color: var(--fg); }
.rung.cur  .bar  {
  background: var(--green);
  box-shadow: 0 0 16px rgba(74,222,128,0.6);
}
.rung.cur  .name { color: var(--green); }
.rung.cur  .uid  { color: var(--green); }
</style>
