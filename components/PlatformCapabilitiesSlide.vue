<template>
  <SlideContainer variant="subtle">
    <SlideHeader 
      title="Platform & Technical Capabilities" 
      subtitle="Speed and safety are not trade-offs — they’re design principles. The platform must enable both." 
      size="lg"
    />
    
    <div class="flex-1 overflow-y-auto px-8 pb-4">
      <ComparisonTable 
        :headers="['Capability', 'Purpose / Business Impact']" 
        :rows="rows" 
        compact 
        header-color="emerald" 
      />
    </div>
  </SlideContainer>
</template>

<script setup lang="ts">
import SlideContainer from './shared/SlideContainer.vue'
import SlideHeader from './shared/SlideHeader.vue'
import SlideFooter from './shared/SlideFooter.vue'
import ComparisonTable from './shared/ComparisonTable.vue'

const rows = [
  {
    cells: [
      'Unified Data / Action APIs (MCP)',
      'AI needs access to the same data and actions as the rest of the system.'
    ]
  },
  {
    cells: [
      'MLOps & Experimentation Layer',
      'Pipelines, evaluation workflows, and lineage tracking; support re-evaluation on drift.'
    ]
  },
  {
    cells: [
      'Observability & Monitoring',
      'Real-time drift/latency dashboards and compliance-ready audit trails.'
    ]
  },
  {
    cells: [
      'AI Gateway',
      'Vendor lock-in prevention. Can you easily switch to a different model or provider?'
    ]
  },
  {
    cells: [
      'Developer Experience',
      'Self-serve testing and clear promotion workflows.'
    ]
  }
]
</script>




