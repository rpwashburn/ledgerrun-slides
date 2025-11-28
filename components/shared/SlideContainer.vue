<template>
  <div class="absolute inset-0 flex flex-col" :class="backgroundClass">
    <!-- Background blur pattern -->
    <div v-if="variant !== 'plain'" class="absolute inset-0" :class="blurOpacity">
      <div class="absolute top-0 right-0 bg-blue-500 rounded-full blur-3xl" :class="blurSize"></div>
      <div class="absolute bottom-0 left-0 bg-emerald-500 rounded-full blur-3xl" :class="blurSize"></div>
    </div>

    <!-- Content (with z-index to appear above background) -->
    <div class="relative z-10 flex flex-col h-full max-h-full">
      <slot />
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'

interface Props {
  variant?: 'default' | 'subtle' | 'dark' | 'plain'
}

const props = withDefaults(defineProps<Props>(), {
  variant: 'subtle'
})

const backgroundClass = computed(() => {
  switch (props.variant) {
    case 'dark':
      return 'bg-gradient-to-br from-[#0B0C10] via-[#111216] to-[#0B0C10] text-white'
    case 'subtle':
      return 'bg-gradient-to-br from-slate-900 via-slate-800 to-slate-900 text-white'
    case 'plain':
      return 'bg-gradient-to-br from-slate-900 via-slate-800 to-slate-900 text-white'
    default:
      return 'bg-gradient-to-br from-slate-900 via-slate-800 to-slate-900 text-white'
  }
})

const blurOpacity = computed(() => {
  return props.variant === 'subtle' ? 'opacity-5' : 'opacity-3'
})

const blurSize = computed(() => {
  return props.variant === 'subtle' ? 'w-96 h-96' : 'w-80 h-80'
})
</script>

<style scoped>
/* Ensure pointer events don't interfere with content */
.absolute.inset-0:not(:first-child) {
  pointer-events: none;
}
</style>

