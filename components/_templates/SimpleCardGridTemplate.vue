<template>
  <SlideContainer variant="subtle">
    <SlideHeader :title="title" :size="headerSize" />
    
    <div class="flex-1 flex items-center px-6 py-2">
      <div class="w-full">
        <div :class="gridClass">
          <ContentCard 
            v-for="(card, index) in cards" 
            :key="index"
            :variant="card.variant || 'default'"
            :border-color="card.borderColor"
            padding="sm"
            :hover="card.hover !== false"
          >
            <div v-if="card.icon" class="flex items-center gap-2 mb-1">
              <IconContainer :variant="card.icon" size="sm">
                <svg class="w-3 h-3 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24" v-html="card.iconSvg || defaultIcon"></svg>
              </IconContainer>
              <h3 :class="['font-bold text-white', titleClass]">{{ card.title }}</h3>
            </div>
            <h3 v-else :class="['font-bold text-white mb-1', titleClass]">{{ card.title }}</h3>
            
            <p :class="['text-slate-300 leading-tight', descriptionClass]">{{ card.description }}</p>
            
            <ul v-if="card.bullets" :class="['mt-1 space-y-0.5 text-slate-300 list-none pl-0', bulletsClass]">
              <li v-for="(bullet, idx) in card.bullets" :key="idx" class="pl-2">
                {{ bullet }}
              </li>
            </ul>
          </ContentCard>
        </div>
        
        <div v-if="footer" class="mt-2">
          <ContentCard variant="accent" border-color="blue" padding="sm" :hover="false">
            <p class="text-xs text-white leading-tight text-center">{{ footer }}</p>
          </ContentCard>
        </div>
      </div>
    </div>
    
    <SlideFooter v-if="slideFooter" :accent-color="footerColor">
      <p class="text-sm font-semibold text-white">{{ slideFooter }}</p>
    </SlideFooter>
  </SlideContainer>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import SlideContainer from '../shared/SlideContainer.vue'
import SlideHeader from '../shared/SlideHeader.vue'
import SlideFooter from '../shared/SlideFooter.vue'
import ContentCard from '../shared/ContentCard.vue'
import IconContainer from '../shared/IconContainer.vue'

interface Card {
  title: string
  description: string
  icon?: 'blue' | 'emerald' | 'amber' | 'red'
  iconSvg?: string
  bullets?: string[]
  variant?: 'default' | 'accent' | 'highlight' | 'gradient'
  borderColor?: 'blue' | 'emerald' | 'amber' | 'red' | 'slate'
  hover?: boolean
}

interface Props {
  title: string
  cards: Card[]
  columns?: 2 | 3 | 4
  footer?: string
  slideFooter?: string
  footerColor?: 'blue' | 'emerald' | 'amber'
  headerSize?: 'sm' | 'md' | 'lg' | 'xl'
  compact?: boolean
}

const props = withDefaults(defineProps<Props>(), {
  columns: 3,
  footerColor: 'blue',
  headerSize: 'lg',
  compact: false
})

const gridClass = computed(() => {
  const cols = props.columns
  return `grid grid-cols-${cols} gap-2`
})

const defaultIcon = '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />'

const titleClass = computed(() => (props.compact ? '!text-[9px] leading-tight' : 'text-sm'))
const descriptionClass = computed(() => (props.compact ? 'text-[9px]' : 'text-xs'))
const bulletsClass = computed(() => (props.compact ? 'text-[8.5px]' : 'text-xs'))
</script>


