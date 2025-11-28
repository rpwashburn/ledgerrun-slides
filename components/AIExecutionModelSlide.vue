<template>
  <SlideContainer variant="subtle">
    <SlideHeader title="Engineering Execution – Rolling out new teams" size="lg" compact />
    
    <div class="flex-1 flex items-center px-6 py-2">
      <div class="w-full space-y-3">
        <ComparisonTable
          :headers="['Model', 'Strengths', 'Risks / Trade-offs']"
          :rows="models"
          :compact="false"
          header-color="blue"
        />
      </div>
    </div>
    
    <SlideFooter accent-color="blue">
      <p class="text-sm font-semibold text-white">
        These team topologies have been highly studied and implemented in the DevOps space and I have direct experience with each of them.
      </p>
    </SlideFooter>
  </SlideContainer>
</template> 

<script setup lang="ts">
import SlideContainer from './shared/SlideContainer.vue'
import SlideHeader from './shared/SlideHeader.vue'
import SlideFooter from './shared/SlideFooter.vue'
import ComparisonTable from './shared/ComparisonTable.vue'

const models = [
  {
    cells: [
      'Centralized Service Team',
      'High consistency, strong governance, unified infra and cost control',
      'Far from customer pain points; slow feedback loop; creates service queue'
    ]
  },
  {
    cells: [
      'Cross-Functional Team',
      'Deep domain context; rapid iteration; direct alignment with business value',
      'Risk of duplication, inconsistent tooling, and fragmented runtimes if not standardized'
    ]
  },
  {
    cells: [
      'Hybrid',
      'Combines speed and standardization; reuses components; easier to govern spend',
      'Requires maturity to manage interfaces between platform and squads; risk of overhead if done too early'
    ]
  }
]
</script>

