<template>
  <SlideContainer variant="subtle">
    <SlideHeader title="Balancing Speed & Reliability" size="lg" compact />
    
    <!-- Tagline under header -->
    <div class="px-6 -mt-3 mb-1">
      <p class="text-[10px] text-slate-300 italic">
        Move fast with guardrails: tiered risk, flags, canaries, zero‑downtime, audit.
      </p>
    </div>
    
    <div class="flex-1 flex items-start px-6 py-1">
      <div class="w-full space-y-2">
        <div class="grid grid-cols-3 gap-2">
          <!-- Environment Gates -->
          <ContentCard border-color="emerald" padding="sm">
            <h3 class="!text-[8px] font-bold text-white mb-1 leading-tight">Environment Gates</h3>
            <ul class="space-y-0.5 text-[9px] leading-tight text-slate-300 list-none pl-0">
              <li class="pl-2">Sandbox → Certified → Production with validation and automated evidence capture</li>
              <li class="pl-2">Change control records, approver sign‑off, versioned artifacts (models/data/config)</li>
            </ul>
          </ContentCard>

          <!-- Feature Flags & Canary Deployments -->
          <ContentCard border-color="blue" padding="sm">
            <h3 class="!text-[8px] font-bold text-white mb-1 leading-tight">Feature Flags & Canary Deployments</h3>
            <ul class="space-y-0.5 text-[9px] leading-tight text-slate-300 list-none pl-0">
              <li class="pl-2">Shadow mode (no‑impact) → canary (1% → 5% → 20% → 50%) → GA</li>
              <li class="pl-2">Per‑customer flags and instant kill switch for rapid rollback</li>
            </ul>
          </ContentCard>

          <!-- Risk Tiers & Change Control -->
          <ContentCard border-color="amber" padding="sm">
            <h3 class="!text-[8px] font-bold text-white mb-1 leading-tight">Risk Tiers & Change Control</h3>
            <ul class="space-y-0.5 text-[9px] leading-tight text-slate-300 list-none pl-0">
              <li class="pl-2">Classify by impact: customer‑impacting > financial > analytics</li>
              <li class="pl-2">Higher tiers require stricter evidence, approvers, and rollout controls</li>
            </ul>
          </ContentCard>

          <!-- Cost & Blast Radius -->
          <ContentCard border-color="red" padding="sm">
            <h3 class="!text-[8px] font-bold text-white mb-1 leading-tight">Cost & Blast Radius</h3>
            <ul class="space-y-0.5 text-[9px] leading-tight text-slate-300 list-none pl-0">
              <li class="pl-2">Pre‑launch cost checks and budgets for new features</li>
              <li class="pl-2">Limit blast radius with scoped rollouts, timeouts, and retries</li>
            </ul>
          </ContentCard>

          <!-- SLOs & Error Budgets -->
          <ContentCard border-color="emerald" padding="sm">
            <h3 class="!text-[8px] font-bold text-white mb-1 leading-tight">SLOs & Error Budgets</h3>
            <ul class="space-y-0.5 text-[9px] leading-tight text-slate-300 list-none pl-0">
              <li class="pl-2">Define latency, availability, accuracy thresholds for AI & core services</li>
              <li class="pl-2">Freeze changes when budgets are exhausted; prioritize reliability work</li>
            </ul>
          </ContentCard>

          <!-- Blue/Green & Fast Rollback -->
          <ContentCard border-color="blue" padding="sm">
            <h3 class="!text-[8px] font-bold text-white mb-1 leading-tight">Blue/Green & Fast Rollback</h3>
            <ul class="space-y-0.5 text-[9px] leading-tight text-slate-300 list-none pl-0">
              <li class="pl-2">Zero‑downtime deploys with traffic shifting and version pinning</li>
              <li class="pl-2">Immutable releases; one‑click rollback with data compatibility checks</li>
            </ul>
          </ContentCard>

          

          <!-- Operational Observability -->
          <ContentCard border-color="red" padding="sm">
            <h3 class="!text-[8px] font-bold text-white mb-1 leading-tight">Operational Observability</h3>
            <ul class="space-y-0.5 text-[9px] leading-tight text-slate-300 list-none pl-0">
              <li class="pl-2">Dashboards and alerts; trace IDs across services</li>
              <li class="pl-2">Runbooks and on‑call response playbooks</li>
            </ul>
          </ContentCard>
        </div>
      </div>
    </div>
    
  </SlideContainer>
</template>

<script setup lang="ts">
import SlideContainer from './shared/SlideContainer.vue'
import SlideHeader from './shared/SlideHeader.vue'
import SlideFooter from './shared/SlideFooter.vue'
import ContentCard from './shared/ContentCard.vue'
</script>

