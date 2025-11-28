<template>
  <div class="flex-shrink-0 relative">
    <!-- Gradient overlay background -->
    <div class="absolute inset-0 backdrop-blur-sm" :class="overlayClass"></div>
    
    <!-- Content -->
    <div class="relative px-8 py-3 border-t" :class="borderClass">
      <slot>
        <p class="text-sm font-semibold leading-snug text-white">
          {{ content }}
        </p>
      </slot>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'

interface Props {
  content?: string
  accentColor?: 'blue' | 'emerald' | 'amber' | 'red'
  compact?: boolean
}

const props = withDefaults(defineProps<Props>(), {
  accentColor: 'blue',
  compact: false
})

const overlayClass = computed(() => {
  switch (props.accentColor) {
    case 'emerald':
      return 'bg-gradient-to-r from-emerald-500/20 via-emerald-600/20 to-emerald-500/20'
    case 'amber':
      return 'bg-gradient-to-r from-amber-500/20 via-orange-500/20 to-amber-500/20'
    case 'red':
      return 'bg-gradient-to-r from-red-500/20 via-red-600/20 to-red-500/20'
    default:
      return 'bg-gradient-to-r from-blue-500/20 via-emerald-500/20 to-blue-500/20'
  }
})

const borderClass = computed(() => {
  switch (props.accentColor) {
    case 'emerald':
      return 'border-emerald-500/30'
    case 'amber':
      return 'border-amber-500/30'
    case 'red':
      return 'border-red-500/30'
    default:
      return 'border-blue-500/30'
  }
})
</script>

