<template>
  <SectionOverviewTemplate
    title="Talent & Organization: Building AI Capability"
    headline="Building AI at LedgerRun means growing a new muscle. This section explores how to approach talent strategy, embed AI across teams, and create a culture where AI becomes part of our DNA."
    :sections="sections"
  />
</template>

<script setup lang="ts">
import SectionOverviewTemplate from './_templates/SectionOverviewTemplate.vue'

const sections = [
  {
    title: 'Talent Strategy',
    items: [
      'Train vs. hire vs. partner decisions',
      'Critical roles: ML engineers, MLOps, compliance',
      'Embedding AI talent to avoid silos'
    ]
  },
  {
    title: 'Culture & Organization',
    items: [
      'Making AI experimentation part of delivery',
      'Customer-centric adoption mindset',
      'Retaining and upskilling talent'
    ]
  }
]
</script>







