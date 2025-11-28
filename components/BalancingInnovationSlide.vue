<template>
  <SlideContainer variant="subtle">
    <SlideHeader title="Balancing Innovation and Customer Deliverables" size="lg" compact />
    
    <div class="flex-1 flex items-center px-6 py-2">
      <div class="w-full">
        <div class="grid grid-cols-2 gap-4">
          <!-- Work is Work -->
          <ContentCard border-color="amber" padding="sm">
            <h3 class="text-lg font-bold text-white mb-2">Work is Work</h3>
            <ul class="space-y-2 text-sm text-slate-300 list-none pl-0">
              <li class="pl-2">LedgerRun operates four delivery teams — Lilly Launch, Pfizer Launch, Contracts, and Core Platform — each with critical near-term deliverables</li>
              <li class="pl-2">Customer work and internal innovation draw from the same finite engineering pool</li>
              <li class="pl-2">Innovation can't come from "extra time." It must be embedded in the cadence of delivery, and planned for in roadmaps</li>
            </ul>
          </ContentCard>

          <!-- Framework for Balance -->
          <ContentCard border-color="emerald" padding="sm">
            <h3 class="text-lg font-bold text-white mb-2">Framework for Balance</h3>
            <div class="space-y-3">
              <div>
                <p class="text-sm font-semibold text-emerald-300 mb-1">Short-Term Wins</p>
                <p class="text-sm text-slate-300">Prioritize features that improve immediate customer experience or unblock launches (e.g., AI-assisted contract redlines or data reconciliation automation required for Lilly / Pfizer launches)</p>
              </div>
              <div>
                <p class="text-sm font-semibold text-blue-300 mb-1">Long-Term Disruption</p>
                <p class="text-sm text-slate-300">Protect ~15–20% of each Quarterly Plan for design spikes, automation, or prototype AI work that improves future velocity</p>
              </div>
            </div>
          </ContentCard>
        </div>
      </div>
    </div>
    
    <SlideFooter accent-color="emerald">
      <p class="text-sm font-semibold text-white">
        Innovation must be planned work, not aspirational "extra time"—protect 15-20% of capacity for AI experiments that compound future velocity. Doesn't have to be a hard commitment each sprint, but should average out over the quarter.
      </p>
    </SlideFooter>
  </SlideContainer>
</template>

<script setup lang="ts">
import SlideContainer from './shared/SlideContainer.vue'
import SlideHeader from './shared/SlideHeader.vue'
import SlideFooter from './shared/SlideFooter.vue'
import ContentCard from './shared/ContentCard.vue'
</script>



