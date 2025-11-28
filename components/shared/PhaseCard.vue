<template>
  <ContentCard 
    :variant="variant"
    :border-color="borderColor"
    padding="sm"
    :hover="false"
  >
    <div class="flex items-start gap-3">
      <div v-if="phaseNumber" class="flex-shrink-0">
        <div 
          class="w-8 h-8 rounded-full flex items-center justify-center font-bold text-white"
          :class="numberClass"
        >
          {{ phaseNumber }}
        </div>
      </div>
      
      <div class="flex-1">
        <h3 class="font-bold text-white mb-1" :class="titleSizeClass">{{ title }}</h3>
        <p v-if="description" class="text-sm text-slate-300 leading-relaxed mb-2">{{ description }}</p>
        
        <ul v-if="bullets" class="space-y-1 text-xs text-slate-300 list-none pl-0">
          <li v-for="(bullet, index) in bullets" :key="index" class="pl-2">
            {{ bullet }}
          </li>
        </ul>
        
        <slot />
      </div>
    </div>
  </ContentCard>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import ContentCard from './ContentCard.vue'

interface Props {
  title: string
  description?: string
  bullets?: string[]
  phaseNumber?: number
  variant?: 'default' | 'accent' | 'highlight' | 'gradient'
  borderColor?: 'blue' | 'emerald' | 'amber' | 'red' | 'slate'
  compact?: boolean
}

const props = withDefaults(defineProps<Props>(), {
  variant: 'default',
  borderColor: 'blue',
  compact: false
})

const numberClass = computed(() => {
  const colorMap = {
    blue: 'bg-gradient-to-br from-blue-500 to-blue-600',
    emerald: 'bg-gradient-to-br from-emerald-500 to-emerald-600',
    amber: 'bg-gradient-to-br from-amber-500 to-amber-600',
    red: 'bg-gradient-to-br from-red-500 to-red-600',
    slate: 'bg-gradient-to-br from-slate-500 to-slate-600'
  }
  return colorMap[props.borderColor || 'blue']
})

const titleSizeClass = computed(() => props.compact ? '!text-sm' : 'text-base')
</script>




