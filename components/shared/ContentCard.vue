<template>
  <div 
    class="backdrop-blur-sm rounded-lg border transition-all duration-300"
    :class="[backgroundClass, borderClass, paddingClass, hoverClass, compactClass]"
  >
    <slot />
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'

interface Props {
  variant?: 'default' | 'accent' | 'highlight' | 'gradient'
  borderColor?: 'blue' | 'emerald' | 'amber' | 'red' | 'slate'
  padding?: 'sm' | 'md' | 'lg'
  hover?: boolean
  compact?: boolean
}

const props = withDefaults(defineProps<Props>(), {
  variant: 'default',
  borderColor: 'slate',
  padding: 'md',
  hover: true,
  compact: false
})

const backgroundClass = computed(() => {
  switch (props.variant) {
    case 'accent':
      return 'bg-gradient-to-r from-blue-500/10 to-emerald-500/10'
    case 'highlight':
      return 'bg-slate-900/30'
    case 'gradient':
      return 'bg-gradient-to-r from-emerald-500/10 to-blue-500/10'
    default:
      return 'bg-slate-800/50'
  }
})

const borderClass = computed(() => {
  const color = props.borderColor
  switch (color) {
    case 'blue':
      return 'border-blue-500/30'
    case 'emerald':
      return 'border-emerald-500/30'
    case 'amber':
      return 'border-amber-500/30'
    case 'red':
      return 'border-red-500/30'
    default:
      return 'border-slate-700/50'
  }
})

const paddingClass = computed(() => {
  switch (props.padding) {
    case 'sm':
      return 'p-2'
    case 'md':
      return 'p-4'
    case 'lg':
      return 'p-6'
    default:
      return 'p-4'
  }
})

const hoverClass = computed(() => {
  return props.hover ? 'hover:border-blue-500/50 hover:shadow-lg' : ''
})

const compactClass = computed(() => {
  return props.compact ? 'text-xs md:text-sm' : ''
})
</script>

