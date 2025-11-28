<template>
  <SlideContainer variant="subtle">
    <SlideHeader title="Building AI Capability – Talent & Organization Strategy" size="lg" compact />

    <!-- Framing line -->
    <div class="px-6 -mt-1">
      <div class="text-[9px] text-slate-300 italic">
        “AI capability isn’t built by a single hire — it’s built by culture, compounding learning, and targetting missing skillsets.”
      </div>
    </div>

    <div class="flex-1 flex items-center px-6 py-1">
      <div class="w-full space-y-2">
        <ComparisonTable
          :headers="['Approach', 'When & Why', 'LedgerRun-Specific Application (Example)']"
          :rows="approaches"
          :compact="true"
          header-color="emerald"
        />
      </div>
    </div>
    <SlideFooter accentColor="emerald">
      <span class="text-[9px]">Goal: A self-sufficient engineering org where every product team can safely build and ship AI features.</span>
    </SlideFooter>
  </SlideContainer>
</template>

<script setup lang="ts">
import SlideContainer from './shared/SlideContainer.vue'
import SlideHeader from './shared/SlideHeader.vue'
import SlideFooter from './shared/SlideFooter.vue'
import ComparisonTable from './shared/ComparisonTable.vue'

const approaches = [
  {
    cells: [
      'Train Existing Engineers',
      'Build internal fluency and confidence. Leverages domain context and ensures adoption across product teams.',
      'Launch AI Chapter: rotational training for senior engineers and tech leads focused on safe LLM use, data privacy, and prompt engineering for clinical ops.'
    ]
  },
  {
    cells: [
      'Hire New Specialists',
      'Accelerate capability in high-impact domains (ML, MLOps, AI Governance and Compliance). Use targeted hiring to seed internal expertise.',
      'Add 2–3 “AI Platform Engineers” to embed within core teams — build reusable components, agent frameworks, and internal copilots.'
    ]
  },
  {
    cells: [
      'Partner with Vendors / Academia',
      'Fill short-term gaps or de-risk early pilots while internal capability ramps.',
      'Partner with trusted healthcare-compliant vendors (e.g., model evaluation, de-identification) while building proprietary data pipelines.'
    ]
  }
]
</script>