<template>
  <SlideContainer variant="subtle">
    <SlideHeader title="AI Role Definitions (Not all roles are required)" size="lg" />
    
    <div class="flex-1 flex items-center px-6 py-4">
      <div class="w-full">
        <div class="grid grid-cols-3 gap-4">
          <!-- LLM / Agentic AI -->
          <ContentCard padding="sm">
            <h3 class="text-sm font-bold text-white mb-1 flex items-center gap-2">
              <IconContainer variant="blue" size="sm">
                <svg class="w-3 h-3 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z" />
                </svg>
              </IconContainer>
              LLM / Agentic AI
            </h3>
            <p class="text-xs text-slate-400 mb-1">Integration & Orchestration</p>
            <ul class="space-y-0.5 text-xs text-slate-300 list-none pl-0">
              <li class="pl-2"><span class="text-white font-semibold">AI Platform Engineer</span> – integrates LLMs with RAG, vector stores, and APIs</li>
              <li class="pl-2"><span class="text-white font-semibold">AI Experience Designer</span> – defines UX for AI copilots and assistants</li>
            </ul>
          </ContentCard>

          <!-- MLOps & Responsible AI -->
          <ContentCard padding="sm" border-color="emerald">
            <h3 class="text-sm font-bold text-white mb-1 flex items-center gap-2">
              <IconContainer variant="emerald" size="sm">
                <svg class="w-3 h-3 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />
                </svg>
              </IconContainer>
              MLOps & Responsible AI
            </h3>
            <ul class="space-y-0.5 text-xs text-slate-300 list-none pl-0">
              <li class="pl-2"><span class="text-white font-semibold">MLOps Lead</span> – owns CI/CD for models, observability, cost tracking</li>
              <li class="pl-2"><span class="text-white font-semibold">Compliance AI Officer</span> – defines governance, privacy, audit, and bias standards</li>
              <li class="pl-2"><span class="text-white font-semibold">Data Engineer</span> – builds and maintains data pipelines and feature stores</li>
            </ul>
          </ContentCard>

          <!-- Predictive ML -->
          <ContentCard padding="sm" border-color="amber">
            <h3 class="text-sm font-bold text-white mb-1 flex items-center gap-2">
              <IconContainer variant="amber" size="sm">
                <svg class="w-3 h-3 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z" />
                </svg>
              </IconContainer>
              Predictive ML
            </h3>
            <p class="text-xs text-slate-400 mb-1">Custom Modeling</p>
            <ul class="space-y-0.5 text-xs text-slate-300 list-none pl-0">
              <li class="pl-2"><span class="text-white font-semibold">ML / Data Scientist</span> – develops forecasting and anomaly detection models</li>
              <li class="pl-2"><span class="text-white font-semibold">Data Analyst</span> – interprets and visualizes predictive insights</li>
            </ul>
          </ContentCard>
        </div>
      </div>
    </div>
    
    <SlideFooter accent-color="emerald">
      <p class="text-sm font-semibold text-white">
        These roles work together to create reliable, compliant, and customer-focused AI systems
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


