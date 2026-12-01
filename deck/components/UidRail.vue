<script setup lang="ts">
const props = defineProps<{ at: number }>()
// climb order, bottom (anon) → top (root)
const rungs = [
  { k: 'anon',     u: 'unauth' },
  { k: 'session',  u: 'web user' },
  { k: 'web-admin',u: 'is_admin=1' },
  { k: 'www-data', u: 'uid=33' },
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
    <div
      v-for="(r, i) in rungs"
      :key="r.k"
      class="rung"
      :class="state(rungs.length - 1 - i)"
    >
      <span class="name">{{ rungs[rungs.length - 1 - i].k }}</span>
      <span class="uid">{{ rungs[rungs.length - 1 - i].u }}</span>
    </div>
  </div>
</template>

<style scoped>
.rail {
  font-family: var(--mono);
  display: flex;
  flex-direction: column;
  gap: 22px;
  width: 232px;
  height: 100%;
  padding: 0 32px 0 4px;
  margin-right: 20px;
  justify-content: center;
  border-right: 2px solid var(--grid);
}
.rung { display: flex; flex-direction: column; gap: 2px; line-height: 1.2; white-space: nowrap; }
.name { font-size: 25px; color: var(--fg); }
.uid { font-size: 20px; color: #8b948e; }

.rung.future .name { color: #9aa39d; }
.rung.future .uid  { color: #b4bbb6; }
.rung.past .name { color: var(--fg); }
.rung.past .uid  { color: #8b948e; }
.rung.cur .name { color: var(--green); font-weight: 700; }
.rung.cur .uid  { color: var(--green-deep); }
</style>
