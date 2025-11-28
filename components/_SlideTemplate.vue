<template>
  <SlideContainer variant="subtle">
    <!-- Header with title and optional subtitle -->
    <SlideHeader 
      title="Your Slide Title" 
      subtitle="Optional subtitle goes here"
      :show-underline="true"
      size="lg"
    />
    
    <!-- Main content area - scrollable if needed -->
    <div class="flex-1 overflow-y-auto px-8 pb-4">
      <div class="space-y-6">
        
        <!-- Example: Content Card -->
        <ContentCard variant="accent" border-color="blue">
          <h2 class="text-xl font-bold text-white mb-2">Section Header</h2>
          <p class="text-slate-300 leading-relaxed">
            Your main content goes here. Use ContentCard for sections with background and borders.
          </p>
        </ContentCard>

        <!-- Example: Grid with Icon Containers -->
        <div class="grid grid-cols-3 gap-4">
          <ContentCard :hover="true">
            <div class="flex items-center gap-3 mb-3">
              <IconContainer variant="blue" size="lg">
                <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                </svg>
              </IconContainer>
              <h3 class="text-lg font-bold text-white">Feature 1</h3>
            </div>
            <p class="text-slate-300 text-sm">Description of this feature or point.</p>
          </ContentCard>

          <ContentCard border-color="emerald" :hover="true">
            <div class="flex items-center gap-3 mb-3">
              <IconContainer variant="emerald" size="lg">
                <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z" />
                </svg>
              </IconContainer>
              <h3 class="text-lg font-bold text-white">Feature 2</h3>
            </div>
            <p class="text-slate-300 text-sm">Description of this feature or point.</p>
          </ContentCard>

          <ContentCard border-color="amber" :hover="true">
            <div class="flex items-center gap-3 mb-3">
              <IconContainer variant="amber" size="lg">
                <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1" />
                </svg>
              </IconContainer>
              <h3 class="text-lg font-bold text-white">Feature 3</h3>
            </div>
            <p class="text-slate-300 text-sm">Description of this feature or point.</p>
          </ContentCard>
        </div>

        <!-- Example: List -->
        <ContentCard>
          <h3 class="text-lg font-bold text-white mb-3">Key Points</h3>
          <ul class="space-y-2 text-slate-300">
            <li><span class="text-white font-semibold">Point 1:</span> Explanation here</li>
            <li><span class="text-white font-semibold">Point 2:</span> Explanation here</li>
            <li><span class="text-white font-semibold">Point 3:</span> Explanation here</li>
          </ul>
        </ContentCard>
      </div>
    </div>

    <!-- Optional Footer -->
    <SlideFooter accent-color="blue">
      <p class="text-sm font-semibold text-white">
        Key takeaway or summary statement goes here.
      </p>
    </SlideFooter>
  </SlideContainer>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import SlideContainer from './shared/SlideContainer.vue'
import SlideHeader from './shared/SlideHeader.vue'
import SlideFooter from './shared/SlideFooter.vue'
import ContentCard from './shared/ContentCard.vue'
import IconContainer from './shared/IconContainer.vue'

// Example: Add reactive state if needed
const exampleData = ref(['Item 1', 'Item 2', 'Item 3'])
</script>

<style scoped>
/* Add component-specific styles here if needed */
/* Global theme styles are already available via theme/style.css and tokens.css */
</style>

<!--
USAGE NOTES:

1. SlideContainer variants:
   - 'subtle' (default): Light blur circles
   - 'dark': Darker background with subtle blur
   - 'plain': No blur circles

2. SlideHeader sizes:
   - 'sm', 'md', 'lg' (default), 'xl'

3. ContentCard variants:
   - 'default': Standard card
   - 'accent': Blue/emerald gradient background
   - 'highlight': Dark highlight
   - 'gradient': Gradient background

4. IconContainer variants:
   - 'blue', 'emerald', 'amber', 'red', 'purple'
   
5. IconContainer sizes:
   - 'sm', 'md' (default), 'lg', 'xl'

6. For Section Overview slides, use:
   import SectionOverviewTemplate from './_templates/SectionOverviewTemplate.vue'
   
   Then pass title, headline, and sections props.
-->
