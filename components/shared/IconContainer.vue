<template>
  <div 
    class="rounded-lg flex items-center justify-center flex-shrink-0"
    :class="[sizeClass, gradientClass, shadowClass]"
  >
    <slot />
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'

interface Props {
  variant?: 'blue' | 'emerald' | 'amber' | 'red' | 'purple'
  size?: 'sm' | 'md' | 'lg' | 'xl'
}

const props = withDefaults(defineProps<Props>(), {
  variant: 'blue',
  size: 'md'
})

const sizeClass = computed(() => {
  switch (props.size) {
    case 'sm':
      return 'w-4 h-4'
    case 'md':
      return 'w-5 h-5'
    case 'lg':
      return 'w-6 h-6'
    case 'xl':
      return 'w-10 h-10'
    default:
      return 'w-5 h-5'
  }
})

const gradientClass = computed(() => {
  switch (props.variant) {
    case 'emerald':
      return 'bg-gradient-to-br from-emerald-500 to-emerald-600'
    case 'amber':
      return 'bg-gradient-to-br from-amber-500 to-amber-600'
    case 'red':
      return 'bg-gradient-to-br from-red-500 to-red-600'
    case 'purple':
      return 'bg-gradient-to-br from-purple-500 to-purple-600'
    default:
      return 'bg-gradient-to-br from-blue-500 to-blue-600'
  }
})

const shadowClass = computed(() => {
  switch (props.variant) {
    case 'emerald':
      return 'shadow-lg shadow-emerald-500/30'
    case 'amber':
      return 'shadow-lg shadow-amber-500/30'
    case 'red':
      return 'shadow-lg shadow-red-500/30'
    case 'purple':
      return 'shadow-lg shadow-purple-500/30'
    default:
      return 'shadow-lg shadow-blue-500/30'
  }
})
</script>

