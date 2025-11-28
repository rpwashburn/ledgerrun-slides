<template>
  <SlideContainer variant="subtle">
    <SlideHeader title="LedgerRun AI Code of Conduct" size="md" compact />
    
    <div class="flex-1 flex items-center px-6 py-1">
      <div class="grid grid-cols-3 gap-1.5 w-full">
          <!-- Data Privacy & Compliance -->
          <ContentCard border-color="red" padding="sm" :compact="true">
            <h3 class="text-xs font-bold text-white mb-0.5">Data Privacy & Compliance</h3>
            <ul class="space-y-0.5 text-xs leading-tight text-slate-300 list-none pl-0">
              <li class="pl-2">No unapproved data sent to third-party LLMs</li>
              <li class="pl-2">Redact identifiable data before submission</li>
              <li class="pl-2">Adhere to GxP, GDPR, and privacy standards</li>
            </ul>
          </ContentCard>

          <!-- Customer-Centric Use -->
          <ContentCard border-color="blue" padding="sm" :compact="true">
            <h3 class="text-xs font-bold text-white mb-0.5">Customer-Centric Use</h3>
            <ul class="space-y-0.5 text-xs leading-tight text-slate-300 list-none pl-0">
              <li class="pl-2">AI improves sponsor and site experience—reducing friction</li>
              <li class="pl-2">Never use AI content directly without human sign-off</li>
            </ul>
          </ContentCard>

          <!-- Continuous Validation -->
          <ContentCard border-color="emerald" padding="sm" :compact="true">
            <h3 class="text-xs font-bold text-white mb-0.5">Continuous Validation</h3>
            <ul class="space-y-0.5 text-xs leading-tight text-slate-300 list-none pl-0">
              <li class="pl-2">Models must have versioning, drift monitoring, accuracy thresholds</li>
              <li class="pl-2">Treat AI like production—test, log, retrain when needed</li>
            </ul>
          </ContentCard>

          <!-- Transparency & Explainability -->
          <ContentCard border-color="amber" padding="sm" :compact="true">
            <h3 class="text-xs font-bold text-white mb-0.5">Transparency</h3>
            <ul class="space-y-0.5 text-xs leading-tight text-slate-300 list-none pl-0">
              <li class="pl-2">Show why an action was taken (source data, reasoning, confidence)</li>
              <li class="pl-2">Users must trace outputs back to inputs</li>
            </ul>
          </ContentCard>

          <!-- Human Accountability -->
          <ContentCard border-color="blue" padding="sm" :compact="true">
            <h3 class="text-xs font-bold text-white mb-0.5">Human Accountability</h3>
            <ul class="space-y-0.5 text-xs leading-tight text-slate-300 list-none pl-0">
              <li class="pl-2">AI assists; people decide. Every output requires human review</li>
              <li class="pl-2">Accountability rests with the team—not the model</li>
            </ul>
          </ContentCard>

          <!-- Bias & Fairness -->
          <ContentCard border-color="emerald" padding="sm" :compact="true">
            <h3 class="text-xs font-bold text-white mb-0.5">Bias & Fairness</h3>
            <ul class="space-y-0.5 text-xs leading-tight text-slate-300 list-none pl-0">
              <li class="pl-2">Periodically test for skewed results</li>
              <li class="pl-2">Use diverse training data and domain expert validation</li>
            </ul>
          </ContentCard>
      </div>
    </div>
    
    <SlideFooter accent-color="red">
      <p class="text-xs font-semibold text-white">
        These principles ensure AI systems are compliant, explainable, and always serve customer needs with human accountability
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

