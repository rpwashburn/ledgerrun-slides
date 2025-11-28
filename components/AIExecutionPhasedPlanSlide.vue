<template>
  <SlideContainer variant="subtle">
    <SlideHeader title="Engineering Execution – Building a New Function (Phased Plan)" size="lg" compact />
    
    <div class="flex-1 flex items-center px-6 py-2">
      <div class="w-full space-y-1.5">
        <ContentCard variant="accent" border-color="blue" padding="sm" :hover="false">
          <p class="text-[10px] text-white text-center leading-tight">
            Building AI at LedgerRun means growing a new muscle. Begin with a Cross-Functional Team that builds shared infrastructure while embedding with feature teams to solve real problems.
          </p>
        </ContentCard>
        
        <!-- All three phases side by side -->
        <div class="grid grid-cols-3 gap-2">
          <PhaseCard
            :phase-number="1"
            title="Cross-Functional Team"
            border-color="blue"
          >
            <p class="text-[9px] text-slate-300 mt-0.5 leading-tight">
              Recruit engineers comfortable with modern AI tooling; embed with receptive feature teams (Contracts, Core Platform). Build domain context and deliver value early.
            </p>
          </PhaseCard>

          <PhaseCard
            :phase-number="2"
            title="Build Centralized Infrastructure"
            border-color="emerald"
          >
            <p class="text-[9px] text-slate-300 mt-0.5 leading-tight">
              Standing up model pipelines, CI/CD, evaluation frameworks, and governance demands concentrated expertise. Build shared infrastructure while embedding with teams.
            </p>
          </PhaseCard>

          <PhaseCard
            :phase-number="3"
            title="Scale with Platform Team"
            border-color="amber"
          >
            <p class="text-[9px] text-slate-300 mt-0.5 leading-tight">
              Once patterns stabilize, spin out dedicated AI Platform Team for shared infra that embeds short-term with teams for new use cases. Central expertise without losing user proximity.
            </p>
          </PhaseCard>
        </div>
      </div>
    </div>
    
    <SlideFooter accent-color="blue">
      <p class="text-sm font-semibold text-white">
        Start embedded to learn fast, build central infrastructure as patterns emerge, then scale with a platform team
      </p>
    </SlideFooter>
  </SlideContainer>
</template>

<script setup lang="ts">
import SlideContainer from './shared/SlideContainer.vue'
import SlideHeader from './shared/SlideHeader.vue'
import SlideFooter from './shared/SlideFooter.vue'
import ContentCard from './shared/ContentCard.vue'
import PhaseCard from './shared/PhaseCard.vue'
</script>

