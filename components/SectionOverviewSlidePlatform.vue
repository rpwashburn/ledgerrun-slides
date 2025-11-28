<template>
  <SectionOverviewTemplate
    title="Platform & Technical Capabilities: Building for Scale & Reliability"
    headline="AI success requires solid infrastructure, clear build/buy/partner choices, and responsible AI for regulated settings."
    :sections="sections"
  />
</template>

<script setup lang="ts">
import SectionOverviewTemplate from './_templates/SectionOverviewTemplate.vue'

const sections = [
  {
    title: 'Platform Foundation',
    items: [
      'Data pipelines, MLOps, monitoring',
      'Build vs. buy vs. partner philosophy',
      'Preparing for agentic AI flows'
    ]
  },
  {
    title: 'Responsible AI',
    items: [
      'Auditability and GxP compliance',
      'Privacy and data governance',
      'Balancing speed with reliability'
    ]
  }
]
</script>




