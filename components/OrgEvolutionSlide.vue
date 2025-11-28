<template>
  <SlideContainer variant="subtle">
    <SlideHeader title="Core AI Roles (Practical LedgerRun Example)" size="lg" />

    <div class="flex-1 overflow-y-auto px-8 pb-4">
      <div class="grid grid-cols-3 gap-3">
        <PhaseCard
          :phase-number="1"
          title="Now — Embed AI Platform Engineers"
          description="Seed capability directly inside product teams to accelerate delivery and learning."
          border-color="blue"
          :compact="true"
        
          :bullets="[
            'Staff Up Embedded AI Platform Engineers',
            'Focus: LLM integration, RAG, agent patterns, and copilot UX',
            'Create reusable components and patterns shared across teams'
          ]"
        />

        <PhaseCard
          :phase-number="2"
          title="Near-term — Stand Up Shared MLOps & Data"
          description="Centralize the platform that supports model delivery, safety, and cost control."
          border-color="emerald"
          :compact="true"
          :bullets="[
            'MLOps builds CI/CD for models, eval/monitoring, and observability',
            'Add a Data Engineer as needed for pipelines and data accessibilty to models',
            'Establish governance: privacy, auditability, responsible AI standards'
          ]"
        />

        <PhaseCard
          :phase-number="3"
          title="Long-term — Add ML/Data Scientists (as needed)"
          description="Introduce specialized modeling only when justified by data and ROI."
          border-color="amber"
          :compact="true"
          :bullets="[
            'Target predictive modeling for high-value use cases',
            'Forecasting, anomaly detection, experimentation when warranted',
            'Scale the function as proven value accumulates'
          ]"
        />
      </div>
    </div>

    <SlideFooter accent-color="emerald">
      A practical path for LedgerRun: embed AI Platform Engineers now, centralize MLOps and data, and add ML/Data Scientists when the need and ROI are clear.
    </SlideFooter>
  </SlideContainer>
</template>

<script setup lang="ts">
import SlideContainer from './shared/SlideContainer.vue'
import SlideHeader from './shared/SlideHeader.vue'
import SlideFooter from './shared/SlideFooter.vue'
import PhaseCard from './shared/PhaseCard.vue'
</script>


