<template>
  <SectionOverviewTemplate
    title="AI Execution Strategy: How We Deliver Value"
    headline="Delivering value with AI succeeds the same way adding any new function (DevOps, Security, QA) does. It requires a plan and cross functional alignment"
    :sections="sections"
  />
</template>

<script setup lang="ts">
import SectionOverviewTemplate from './_templates/SectionOverviewTemplate.vue'

const sections = [
  {
    title: 'Scope',
    items: [
      'Program structure: centralized, embedded, hybrid',
      'First 2–3 initiatives to launch'
    ]
  },
  {
    title: 'Working model',
    items: [
      'Tradeoffs: wins vs bets; innovation vs reliability',
      'Alignment: Eng × Product × Business cadence & metrics'
    ]
  }
]
</script>
