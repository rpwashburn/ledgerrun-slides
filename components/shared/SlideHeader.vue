<template>
  <div class="flex-shrink-0" :class="paddingClass">
    <h1 :class="titleSizeClass" class="font-bold bg-gradient-to-r from-white to-slate-300 bg-clip-text text-transparent">
      {{ title }}
    </h1>
    <p v-if="subtitle" class="text-slate-300 mt-2" :class="subtitleSizeClass">
      {{ subtitle }}
    </p>
    <div 
      v-if="showUnderline" 
      class="h-0.5 bg-gradient-to-r from-blue-500 to-emerald-500 rounded-full"
      :class="underlineClass"
    ></div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'

interface Props {
  title: string
  subtitle?: string
  showUnderline?: boolean
  size?: 'sm' | 'md' | 'lg' | 'xl'
  compact?: boolean
}

const props = withDefaults(defineProps<Props>(), {
  showUnderline: true,
  size: 'lg',
  compact: false
})

const paddingClass = computed(() => {
  if (props.compact) {
    return 'pt-2 pb-1 px-6'
  }
  switch (props.size) {
    case 'sm':
      return 'pt-2 pb-1 px-6'
    case 'md':
      return 'pt-3 pb-2 px-8'
    case 'lg':
      return 'pt-4 pb-2 px-10'
    case 'xl':
      return 'pt-6 pb-3 px-12'
    default:
      return 'pt-4 pb-2 px-10'
  }
})

const titleSizeClass = computed(() => {
  switch (props.size) {
    case 'sm':
      return 'text-lg'
    case 'md':
      return 'text-xl'
    case 'lg':
      return 'text-2xl'
    case 'xl':
      return 'text-3xl'
    default:
      return 'text-2xl'
  }
})

const subtitleSizeClass = computed(() => {
  switch (props.size) {
    case 'sm':
      return 'text-sm'
    case 'md':
      return 'text-base'
    case 'lg':
      return 'text-lg'
    case 'xl':
      return 'text-xl'
    default:
      return 'text-lg'
  }
})

const underlineClass = computed(() => {
  return props.showUnderline ? 'w-16 mt-1.5' : 'w-0'
})
</script>

<style scoped>
h1 {
  font-family: var(--font-display);
}
</style>

