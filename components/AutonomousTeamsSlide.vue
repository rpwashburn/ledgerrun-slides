<template>
  <SlideContainer variant="subtle">
    <SlideHeader title="Anatomy of a Cross-Functional Team at LedgerRun" size="lg" compact />

    <div class="flex-1 flex items-center px-6 py-2">
      <div class="w-full space-y-3">
        <div class="grid grid-cols-3 gap-3">
          <!-- Column 1: Ownership & Roles -->
          <ContentCard border-color="emerald" padding="sm">
            <h3 class="text-base font-bold text-white mb-2">Ownership & Roles</h3>
            <ul class="space-y-1 text-xs text-slate-300 list-none pl-0">
              <li><strong>Each team owns a product area end-to-end</strong> — from roadmap to production to support.</li>
              <li><strong>Product Manager → the “What and Why”</strong> — defines outcomes, success metrics, and prioritization.</li>
              <li><strong>Engineering Lead → the “How”</strong> — designs technical approach, drives delivery quality, and removes blockers.</li>
              <li><strong>Design / QA / DevOps etc.</strong> — Augments the team with domain expertise and specialized skills.</li>
            </ul>
          </ContentCard>

          <!-- Column 2: Operating Rhythm -->
          <ContentCard border-color="blue" padding="sm">
            <h3 class="text-base font-bold text-white mb-2">Operating Rhythm</h3>
            <ul class="space-y-1 text-xs text-slate-300 list-none pl-0">
              <li><strong>Weekly Demos</strong> — show progress, gather feedback early.</li>
              <li><strong>Bi-weekly Planning Sync</strong> — PM + Eng + Design prioritize and commit together.</li>
              <li><strong>Quarterly Cross-Team Planning</strong> — align dependencies and resource needs.</li>
              <li><strong>Chapters</strong> — horizontal forums (Java, DevOps, Security, AI) to share patterns and govern standards.</li>
            </ul>
          </ContentCard>

          <!-- Column 3: Alignment & Outcomes -->
          <ContentCard border-color="amber" padding="sm">
            <h3 class="text-base font-bold text-white mb-2">Alignment & Outcomes</h3>
            <ul class="space-y-1 text-xs text-slate-300 list-none pl-0">
              <li><strong>OKRs link to business goals</strong> — every initiative maps to measurable customer or revenue impact.</li>
              <li><strong>Shared dashboards & post-launch reviews</strong> to track quality, speed, and customer adoption.</li>
              <li><strong>Autonomy with accountability:</strong> teams decide implementation but report on results.</li>
              <li><strong>Celebrate learning:</strong> retros capture wins and misses to improve next cycle.</li>
            </ul>
          </ContentCard>
        </div>

        <ContentCard variant="accent" border-color="emerald" padding="sm" :hover="false">
          <p class="text-sm text-white text-center">
            Each LedgerRun team combines all the disciplines to own a business problem from idea to impact — balancing autonomy with clear metrics and shared governance through Chapters and Guilds.
          </p>
        </ContentCard>
      </div>
    </div>
  </SlideContainer>
</template>

<script setup lang="ts">
import SlideContainer from './shared/SlideContainer.vue'
import SlideHeader from './shared/SlideHeader.vue'
import SlideFooter from './shared/SlideFooter.vue'
import ContentCard from './shared/ContentCard.vue'
</script>