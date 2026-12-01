<script setup lang="ts">
import { onUnmounted, ref } from 'vue'
import { gsap } from 'gsap'
import { onSlideEnter, onSlideLeave, useNav } from '@slidev/client'

const root = ref<HTMLElement>()
const { isPrintMode } = useNav()
const reducedMotion = matchMedia('(prefers-reduced-motion: reduce)').matches
let ctx: gsap.Context | undefined

onSlideEnter(() => {
  if (isPrintMode.value || reducedMotion || !root.value) return
  ctx = gsap.context(() => {
    gsap.from('.reveal', {
      opacity: 0,
      y: 18,
      duration: 0.5,
      stagger: 0.14,
      ease: 'power2.out',
    })
  }, root.value)
})
onSlideLeave(() => ctx?.revert())
onUnmounted(() => ctx?.revert())
</script>

<template>
  <div ref="root"><slot /></div>
</template>
