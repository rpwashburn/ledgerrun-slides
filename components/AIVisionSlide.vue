<template>
  <SlideContainer variant="subtle">
    <SlideHeader 
      title="Vision for AI Adoption — Where We Differentiate vs. Follow" 
      size="lg" 
      compact 
    />

    <!-- Content -->
    <div class="flex-1 flex items-center px-3 pb-1">
      <div class="w-full space-y-1">
        <div class="grid grid-cols-2 gap-1">
          <!-- Differentiate -->
          <ContentCard border-color="emerald" padding="sm">
            <div class="flex items-center gap-1.5 mb-0.5">
              <IconContainer variant="emerald" size="sm">
                <svg class="w-2.5 h-2.5 text-white" viewBox="0 0 24 24" fill="none" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                </svg>
              </IconContainer>
              <h2 class="!text-[10px] font-extrabold text-white leading-tight">Differentiate (Where Context = Advantage)</h2>
            </div>
            <ul class="space-y-0.5 text-[7.5px] text-slate-200 leading-tight list-none pl-0">
              <li class="pl-2">
                <span class="text-white font-semibold">Protocol‑to‑Budget Intelligence:</span>
                Fine-Tune models to map complex procedures → CPT / research codes accurately; generic LLMs can't reason over sponsor‑specific coding logic or payment policies.
              </li>
              <li class="pl-2">
                <span class="text-white font-semibold">Clinical‑Financial Data Reconciliation:</span>
                Create internal ML pipeline that learns from EDC exports and contract rules to predict budget issues before they occur.
              </li>
              <li class="pl-2">
                <span class="text-white font-semibold">Explainable Audit Layer:</span>
                Invest in AI explainability and lineage—so every automated budget decision can be defended to auditors and sponsors.
              </li>
              <li class="pl-2">
                <span class="text-white font-semibold">Embedded Agentic Workflows:</span>
                Design AI to operate inside ClinRun (detect → validate → draft → route), aligned to existing approvals and compliance flows.
              </li>
            </ul>
          </ContentCard>

          <!-- Follow -->
          <ContentCard padding="sm">
            <div class="flex items-center gap-1.5 mb-0.5">
              <IconContainer variant="blue" size="sm">
                <svg class="w-2.5 h-2.5 text-white" viewBox="0 0 24 24" fill="none" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6M5 8h14" />
                </svg>
              </IconContainer>
              <h2 class="!text-[10px] font-extrabold text-white leading-tight">Follow (Where Many Need the Same Thing)</h2>
            </div>
            <ul class="space-y-0.5 text-[7.5px] text-slate-200 leading-tight list-none pl-0">
              <li class="pl-2">
                <span class="text-white font-semibold">AI Contract Review / Redlining:</span>
                Investigate off‑the‑shelf tools for redlines and clause summaries; don't build generic features lots of companies already need.
              </li>
              <li class="pl-2">
                <span class="text-white font-semibold">Models & Hosting:</span>
                Use OpenAI / Anthropic for text, embeddings, and hosting—focus our effort on orchestration and quality checks. Leverage Open Source Hugging Face models for specialized tasks.
              </li>
              <li class="pl-2">
                <span class="text-white font-semibold">Plumbing:</span>
                Use proven services for OCR, vector stores, and baseline NLP. 
              </li>
            </ul>
          </ContentCard>
        </div>

        <!-- Bottom statements -->
        <div class="grid grid-cols-3 gap-1">
          <ContentCard variant="gradient" border-color="emerald" padding="sm" :hover="false">
            <div class="text-center">
              <p class="text-[7.5px] text-emerald-200 leading-tight font-semibold mb-0.5">Optimize around user outcomes</p>
              <p class="text-[7.5px] text-slate-200 leading-tight">Combine general‑purpose AI with domain‑trained models that encode LedgerRun's unique data (protocols, budgets, EDC events).</p>
            </div>
          </ContentCard>
          <ContentCard variant="accent" border-color="blue" padding="sm" :hover="false">
            <div class="text-center">
              <p class="text-[7.5px] text-blue-200 leading-tight font-semibold mb-0.5">Shorter cycles, fewer QC errors</p>
              <p class="text-[7.5px] text-slate-200 leading-tight">LedgerRun differentiates on how AI understands and applies trial‑specific financial logic.</p>
            </div>
          </ContentCard>
          <ContentCard padding="sm" :hover="false">
            <div class="text-center">
              <p class="text-[7.5px] text-white leading-tight font-semibold mb-0.5">Our moat = data + workflows</p>
              <p class="text-[7.5px] text-slate-200 leading-tight">Years of sponsor‑site experience and proprietary workflows others can't replicate quickly.</p>
            </div>
          </ContentCard>
        </div>
      </div>
    </div>

    <!-- Footer -->
    <SlideFooter accent-color="blue">
      <p class="text-sm font-semibold leading-snug text-white">
        Differentiate where our context matters; buy standard tools when others need the same thing.
      </p>
    </SlideFooter>
  </SlideContainer>
</template>

<script setup lang="ts">
import SlideContainer from './shared/SlideContainer.vue'
import SlideHeader from './shared/SlideHeader.vue'
import SlideFooter from './shared/SlideFooter.vue'
import ContentCard from './shared/ContentCard.vue'
import IconContainer from './shared/IconContainer.vue'
</script>
