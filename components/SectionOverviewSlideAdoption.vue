<template>
  <SectionOverviewTemplate
    title="AI Adoption POV: Where AI Creates Value"
    headline="What is 'AI' and where does it create value for LedgerRun."
    :sections="sections"
  />
</template>

<script setup lang="ts">
import SectionOverviewTemplate from './_templates/SectionOverviewTemplate.vue'

const sections = [
  {
    title: 'Scope',
    items: [
      'Customer expectations & competitive threats',
      'Defining AI; most relevant types for LedgerRun'
    ]
  },
  {
    title: 'Decision lenses',
    items: [
      'Adoption vision: where we differentiate vs follow',
      'AI as integrated capability vs separate product'
    ]
  }
]
</script>
