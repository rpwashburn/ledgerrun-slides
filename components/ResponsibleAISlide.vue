<template>
  <SlideContainer variant="subtle">
    <SlideHeader 
      title="Responsible AI — Priority"
      subtitle="Requirement to know where the data is coming from, how it's being used, and the actions taken because of it. Not just a policy document, but an engineering feature."
    />
    
    <div class="flex-1 overflow-y-auto px-6 pb-2">
      <div class="grid grid-cols-2 gap-3">
        <!-- Data Privacy / Opt Out -->
        <ContentCard border-color="emerald" padding="md">
          <h3 class="!text-[9px] font-bold text-white mb-1 leading-tight">Data Privacy / Opt Out</h3>
          <ul class="space-y-1 text-[10px] leading-tight text-slate-300 list-none pl-0">
            <li class="pl-2">Data destination transparency; auditable logs of access and use</li>
            <li class="pl-2">Per‑sponsor opt‑outs at model/provider level; enforced by policy</li>
            <li class="pl-2">No unapproved third‑party LLMs; PII redaction; signed approvals</li>
          </ul>
          <div class="mt-2">
            <p class="text-[9px] text-slate-200 font-semibold leading-tight">Examples</p>
            <ul class="space-y-0.5 text-[9px] leading-tight text-slate-300 list-none pl-0">
              <li class="pl-2">Sponsor‑level toggle disables OpenAI; system auto‑routes to approved on‑prem model with audit log of the fallback.</li>
              <li class="pl-2">Monthly data egress report per sponsor shows endpoints, volume, and purpose of use.</li>
            </ul>
          </div>
        </ContentCard>

        <!-- Red Teaming for Model Bias -->
        <ContentCard border-color="blue" padding="md">
          <h3 class="!text-[9px] font-bold text-white mb-1 leading-tight">Red Teaming for Model Bias</h3>
          <ul class="space-y-1 text-[10px] leading-tight text-slate-300 list-none pl-0">
            <li class="pl-2">Routine red teaming with representative cohorts; measure disparate impact</li>
            <li class="pl-2">Pre‑deployment fairness thresholds; rollback on breach</li>
            <li class="pl-2">Human review for high‑impact decisions; require explainability</li>
          </ul>
          <div class="mt-2">
            <p class="text-[9px] text-slate-200 font-semibold leading-tight">Examples</p>
            <ul class="space-y-0.5 text-[9px] leading-tight text-slate-300 list-none pl-0">
              <li class="pl-2">Synthetic cohort test flags higher denial rates for certain site profiles; mitigation PR adjusts prompts and provider.</li>
              <li class="pl-2">Release gate blocks when false‑positive disparity >1.25×; automatic rollback and alert to model owners.</li>
            </ul>
          </div>
        </ContentCard>
      </div>
    </div>
  </SlideContainer>
</template>

<script setup lang="ts">
import SlideContainer from './shared/SlideContainer.vue'
import SlideHeader from './shared/SlideHeader.vue'
import ContentCard from './shared/ContentCard.vue'
</script>




