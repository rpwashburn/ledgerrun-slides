<template>
  <SlideContainer variant="subtle">
    <SlideHeader :title="title" size="lg" />
    
    <div class="flex-1 flex items-center px-10 py-2">
      <div class="max-w-5xl mx-auto w-full">
        <div class="space-y-4">
          <!-- Headline card -->
          <ContentCard variant="accent" border-color="blue" padding="md">
            <p class="text-xl text-white leading-relaxed font-medium">
              {{ headline }}
            </p>
          </ContentCard>

          <!-- Sections card with two columns -->
          <ContentCard padding="md">
            <p class="text-xl text-slate-300 leading-relaxed mb-3">{{ sectionsLabel }}</p>
            <div class="grid grid-cols-2 gap-3 text-slate-300">
              <ContentCard 
                v-for="(section, index) in sections" 
                :key="index"
                variant="highlight"
                :hover="false"
                padding="sm"
              >
                <h3 class="text-lg text-white font-semibold mb-1">{{ section.title }}</h3>
                <ul class="list-disc list-inside space-y-0.5 text-base">
                  <li v-for="(item, idx) in section.items" :key="idx">{{ item }}</li>
                </ul>
              </ContentCard>
            </div>
          </ContentCard>
        </div>
      </div>
    </div>
  </SlideContainer>
</template>

<script setup lang="ts">
import SlideContainer from '../shared/SlideContainer.vue'
import SlideHeader from '../shared/SlideHeader.vue'
import ContentCard from '../shared/ContentCard.vue'

interface Section {
  title: string
  items: string[]
}

interface Props {
  title: string
  headline: string
  sectionsLabel?: string
  sections: Section[]
}

withDefaults(defineProps<Props>(), {
  sectionsLabel: 'This section covers:'
})
</script>

