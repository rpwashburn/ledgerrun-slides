<template>
  <SlideContainer variant="subtle">
    <SlideHeader title="AI Capabilities: Build vs. Buy vs. Partner" size="lg" compact />
    
    <div class="flex-1 flex items-center px-6 py-2">
      <div class="grid grid-cols-3 gap-2 w-full">
          <!-- Build -->
          <ContentCard border-color="emerald" padding="sm">
            <div class="flex items-center gap-2 mb-1">
              <IconContainer variant="emerald" size="sm">
                <svg class="w-3 h-3 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m4-4h1m-1 4h1m-5 10v-5a1 1 0 011-1h2a1 1 0 011 1v5m-4 0h4" />
                </svg>
              </IconContainer>
              <h3 class="text-sm font-bold text-white">Build</h3>
            </div>
            <p class="text-xs text-slate-400 mb-1 font-semibold leading-tight">ClinRun IP: payments logic, contracting workflows, data access, and QC pipelines</p>
            <ul class="space-y-0.5 text-[9px] leading-tight text-slate-300 list-none pl-0">
              <li class="pl-2">Payments core: invoiceable logic, split pro‑forma, roles, advance payments</li>
              <li class="pl-2">Contracting: budgets, financial exhibits, fallback language assist (human review)</li>
              <li class="pl-2">Email invoice ingestion: parsing + QC against ClinRun data, exception handling</li>
              <li class="pl-2">Self‑service data access (reporting views, APIs) with compliance audit trails</li>
            </ul>
            <p class="text-xs text-emerald-200 mt-1 italic leading-tight">Own where LedgerRun differentiates and trust depends on accuracy.</p>
          </ContentCard>

          <!-- Buy -->
          <ContentCard border-color="blue" padding="sm">
            <div class="flex items-center gap-2 mb-1">
              <IconContainer variant="blue" size="sm">
                <svg class="w-3 h-3 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
                </svg>
              </IconContainer>
              <h3 class="text-sm font-bold text-white">Buy</h3>
            </div>
            <p class="text-xs text-slate-400 mb-1 font-semibold leading-tight">Commodity platforms and primitives that don’t differentiate</p>
            <ul class="space-y-0.5 text-[9px] leading-tight text-slate-300 list-none pl-0">
              <li class="pl-2">Observability & uptime: Datadog + StatusPage tie‑in</li>
              <li class="pl-2">OCR/NLP primitives for invoices and protocols</li>
              <li class="pl-2">AI model providers via gateway (avoid lock‑in)</li>
              <li class="pl-2">Office authoring stack (Word templating)</li>
            </ul>
            <p class="text-xs text-blue-200 mt-1 italic leading-tight">Speed without distraction; focus eng time on ClinRun value.</p>
          </ContentCard>

          <!-- Partner -->
          <ContentCard border-color="amber" padding="sm">
            <div class="flex items-center gap-2 mb-1">
              <IconContainer variant="amber" size="sm">
                <svg class="w-3 h-3 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z" />
                </svg>
              </IconContainer>
              <h3 class="text-sm font-bold text-white">Partner</h3>
            </div>
            <p class="text-xs text-slate-400 mb-1 font-semibold leading-tight">AI safety, evaluation, and compliance partners for regulated use</p>
            <ul class="space-y-0.5 text-[9px] leading-tight text-slate-300 list-none pl-0">
              <li class="pl-2">Model safety guardrails: PII/jailbreak detection, toxicity moderation, policy filters</li>
              <li class="pl-2">LLM evaluation & red‑teaming: golden sets, grounded metrics, production canaries</li>
              <li class="pl-2">De‑identification/pseudonymization for training and inference data</li>
              <li class="pl-2">Human‑in‑the‑loop annotation for eval sets and audit evidence</li>
              <li class="pl-2">GxP validation documentation services for AI workflows</li>
            </ul>
            <p class="text-xs text-amber-200 mt-1 italic leading-tight">Use partners for AI safety/eval; keep ClinRun focused on domain logic.</p>
          </ContentCard>
      </div>
    </div>
  </SlideContainer>
</template>

<script setup lang="ts">
import SlideContainer from './shared/SlideContainer.vue'
import SlideHeader from './shared/SlideHeader.vue'
import SlideFooter from './shared/SlideFooter.vue'
import ContentCard from './shared/ContentCard.vue'
import IconContainer from './shared/IconContainer.vue'
</script>

