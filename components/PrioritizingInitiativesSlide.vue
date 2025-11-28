<template>
  <SlideContainer variant="subtle">
    <SlideHeader title="Prioritizing High-Impact, Low-Friction Starts" size="lg" />

    <div class="flex-1 flex items-center px-6 py-2">
      <div class="w-full space-y-2">
        <ContentCard variant="accent" border-color="blue" padding="sm" :hover="false">
          <p class="text-xs text-white leading-tight text-center">
            Start where the data is strong, the pain is visible, and today’s AI tools can deliver measurable efficiency without disruption.
          </p>
        </ContentCard>

        <ComparisonTable
          :headers="['Initiative', 'Why Start Here (Business Rationale)', 'Why It Works Now (Tech Readiness)']"
          :rows="rows"
          :compact="false"
          header-color="blue"
        />
      </div>
    </div>
  </SlideContainer>
</template>

<script setup lang="ts">
import SlideContainer from './shared/SlideContainer.vue'
import SlideHeader from './shared/SlideHeader.vue'
import ContentCard from './shared/ContentCard.vue'
import ComparisonTable from './shared/ComparisonTable.vue'

const rows = [
  {
    cells: [
      'Data Reconciliation Assistant',
      'Manual QC consumes significant delivery time and delays invoicing — automating reconciliation shows immediate cycle-time savings and accuracy improvements.',
      'Structured data already exists in ClinRun; off-the-shelf AI models can compare fields and flag mismatches reliably with human review for edge cases.'
    ]
  },
  {
    cells: [
      'Protocol-to-Budget Mapper',
      'Converting lengthy trial protocols into budget inputs is repetitive and slows proposal turnaround — automating this step speeds customer response.',
      'Modern document-understanding models handle semi-structured PDFs well; no training required, just on the output format.'
    ]
  },
  {
    cells: [
      'Contract Intelligence Engine',
      'Contract review is a major cost / time driver; surfacing risky clauses and variances shortens negotiation cycles and reduces compliance risk.',
      'Existing language models can classify and summarize legal text accurately when grounded on LedgerRun’s clause library — no new data collection needed. Potential for off the shelf solutions.'
    ]
  }
]
</script>