<template>
  <SlideContainer variant="subtle">
    <div class="flex-1 flex flex-col justify-center items-center px-16">
      <div class="max-w-4xl">

        <!-- Name + Subtitle -->
        <div class="text-center mb-12">
          <h1 class="text-6xl font-bold mb-3 bg-gradient-to-r from-white to-slate-300 bg-clip-text text-transparent" style="font-family: var(--font-display)">
            Ryan Washburn
          </h1>
          <p class="text-xl text-blue-400 font-medium">VP of Engineering — Strategy, Execution, and Growth</p>
        </div>

        <!-- Two Columns -->
        <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-10">
          
          <!-- Leadership -->
          <ContentCard variant="accent" border-color="emerald" padding="sm">
            <div class="space-y-2 text-center">
              <h3 class="text-lg font-semibold text-white">Proven Engineering Leadership</h3>
              <p class="text-slate-300 text-sm leading-snug">
                VP of Engineering at Villa Homes and former Senior Director at Storable.  
                Built and scaled high-performing teams across DevOps, Security, AI, and Product Engineering.  
              </p>
            </div>
          </ContentCard>

          <!-- Technical Depth -->
          <ContentCard variant="accent" border-color="amber" padding="sm">
            <div class="space-y-2 text-center">
              <h3 class="text-lg font-semibold text-white">Technical Foundation & Scale</h3>
              <p class="text-slate-300 text-sm leading-snug">
                Deep background in Software Engineering, DevOps modernization, and cloud infrastructure.  
                Focused on balancing reliability, velocity, and cost efficiency to support growth.
              </p>
            </div>
          </ContentCard>
        </div>

        <!-- Tagline -->
        <div class="text-center">
          <p class="text-base text-slate-400 italic">
            Building teams and platforms that deliver speed, reliability, and measurable business impact.
          </p>
        </div>

      </div>
    </div>
  </SlideContainer>
</template>

<script setup lang="ts">
import SlideContainer from './shared/SlideContainer.vue'
import ContentCard from './shared/ContentCard.vue'
</script>