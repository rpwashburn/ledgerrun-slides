<template>
  <SlideContainer variant="subtle">
    <SlideHeader :title="sectionTitle" size="sm" />
    
    <div class="flex-1 px-4 pb-2 flex flex-col min-h-0">
      <!-- Vertical timeline with 3 phases -->
      <div class="flex-1 relative">
        <!-- Central timeline spine -->
        <div :class="[
          'absolute left-1/2 transform -translate-x-1/2 top-0 bottom-0 w-px',
          sectionGradient
        ]"></div>
        
        <!-- Phases alternating left and right -->
        <div class="h-full flex flex-col justify-evenly">
          <div v-for="(phase, index) in sectionPhases" :key="index" 
               :class="['flex items-center', index % 2 === 0 ? 'justify-start' : 'justify-end']">
            
            <!-- Phase card -->
            <div :class="['w-[47%] relative']">
              <div :class="[
                'rounded border px-1 py-0.5',
                `border-${phase.icon}-500/30`,
                'bg-slate-800/40'
              ]">
                <!-- Phase title -->
                <div class="text-[10px] font-bold text-white leading-tight mb-0.5 text-center">{{ phase.title }}</div>
                
                <!-- Description -->
                <p class="text-[7px] text-slate-300 leading-tight mb-0.5">{{ phase.description }}</p>
                
                <!-- Technical bullets -->
                <ul class="space-y-0 list-disc list-inside pl-3">
                  <li v-for="(bullet, idx) in phase.bullets" :key="idx" class="text-[6.5px] text-slate-400 leading-[1.3]">
                    {{ bullet }}
                  </li>
                </ul>
              </div>
              
              <!-- Connection line to center -->
              <div :class="[
                'absolute top-1/2 transform -translate-y-1/2 h-px',
                index % 2 === 0 ? 'right-0 translate-x-full' : 'left-0 -translate-x-full',
                'w-5',
                getPhaseBorderColor(phase.icon)
              ]"></div>
            </div>
            
            <!-- Timeline dot -->
            <div class="absolute left-1/2 transform -translate-x-1/2">
              <div :class="[
                'w-2 h-2 rounded-full border border-slate-900',
                getPhaseGradient(phase.icon)
              ]"></div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </SlideContainer>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import SlideContainer from './shared/SlideContainer.vue'
import SlideHeader from './shared/SlideHeader.vue'

interface Props {
  section?: 'foundation' | 'development' | 'maturity'
}

const props = withDefaults(defineProps<Props>(), {
  section: 'foundation'
})

const getPhaseGradient = (variant: string) => {
  const gradients = {
    blue: 'bg-gradient-to-br from-blue-400 to-blue-600',
    emerald: 'bg-gradient-to-br from-emerald-400 to-emerald-600',
    amber: 'bg-gradient-to-br from-amber-400 to-amber-600',
    red: 'bg-gradient-to-br from-red-400 to-red-600'
  }
  return gradients[variant as keyof typeof gradients] || 'bg-slate-600'
}

const getPhaseBorderColor = (variant: string) => {
  const colors = {
    blue: 'bg-blue-500/40',
    emerald: 'bg-emerald-500/40',
    amber: 'bg-amber-500/40',
    red: 'bg-red-500/40'
  }
  return colors[variant as keyof typeof colors] || 'bg-slate-500/40'
}

const sectionTitle = computed(() => {
  const titles = {
    foundation: 'Agentic AI Platform — Foundation Phase',
    development: 'Agentic AI Platform — Development Phase',
    maturity: 'Agentic AI Platform — Maturity Phase'
  }
  return titles[props.section]
})

const sectionGradient = computed(() => {
  const gradients = {
    foundation: 'bg-gradient-to-b from-blue-500/40 to-blue-500/20',
    development: 'bg-gradient-to-b from-emerald-500/40 to-emerald-500/20',
    maturity: 'bg-gradient-to-b from-amber-500/40 to-amber-500/20'
  }
  return gradients[props.section]
})

const allPhases = [
  {
    phaseNumber: 0,
    title: 'Phase 0 — Stabilize Core',
    description: 'Harden the baseline so AI will not jeopardize reliability.',
    icon: 'blue' as const,
    iconSvg: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>',
    bullets: [
      'Blue/green, zero-downtime deploys',
      'SLOs + alerts (uptime, latency, errors)',
      'Unified tracing across services'
    ]
  },
  {
    phaseNumber: 1,
    title: 'Phase 1 — CI/CD for AI',
    description: 'Treat models/data like code with instant rollback.',
    icon: 'emerald' as const,
    iconSvg: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 4v16m8-8H4"/>',
    bullets: [
      'Registry for models/datasets/prompts',
      'Canary + shadow promotion jobs',
      'One-click rollback + freeze versions'
    ]
  },
  {
    phaseNumber: 2,
    title: 'Phase 2 — Evaluation First',
    description: 'Prove value/safety before any user impact.',
    icon: 'amber' as const,
    iconSvg: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v8m-4-4h8"/>',
    bullets: [
      'Golden sets & offline harness',
      'Staging shadow evals on prod traffic',
      'Quality/drift gates that block release'
    ]
  },
  {
    phaseNumber: 3,
    title: 'Phase 3 — Safety Rails & Gateway',
    description: 'Centralize policy so vendors and models are swappable.',
    icon: 'red' as const,
    iconSvg: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v6m-6 4h12"/>',
    bullets: [
      'AI gateway: provider switch + quotas',
      'PII/PHI redaction, jailbreak/toxicity filters',
      'Retry/backoff, circuit-breakers'
    ]
  },
  {
    phaseNumber: 4,
    title: 'Phase 4 — Data & Action Contracts',
    description: 'Give agents safe, consistent interfaces to ClinRun.',
    icon: 'blue' as const,
    iconSvg: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 6h12v12H6z"/>',
    bullets: [
      'Read APIs with strict schemas & lineage',
      'Scoped Action APIs (least privilege)',
      'Immutable, queryable audit logs'
    ]
  },
  {
    phaseNumber: 5,
    title: 'Phase 5 — Identity & Policy',
    description: 'Every agent is an identity with signed actions.',
    icon: 'emerald' as const,
    iconSvg: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>',
    bullets: [
      'Per-agent identity & secrets isolation',
      'RBAC/ABAC over tools & records',
      'Signed requests + non-repudiation'
    ]
  },
  {
    phaseNumber: 6,
    title: 'Phase 6 — Controlled Rollouts',
    description: 'Expose capabilities gradually; preserve trust.',
    icon: 'amber' as const,
    iconSvg: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12h18"/>',
    bullets: [
      'Feature flags by tenant/study',
      'Canary step-ups + cohort analysis',
      'Global kill switch'
    ]
  },
  {
    phaseNumber: 7,
    title: 'Phase 7 — Agent Orchestration',
    description: 'Event-driven, policy-aware agentic flows.',
    icon: 'emerald' as const,
    iconSvg: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6l6 6-6 6-6-6 6-6z"/>',
    bullets: [
      'Pub/sub choreography with retries & idempotency',
      'Sandboxes for tools (quotas, rate-limits)',
      'Human-in-the-loop checkpoints'
    ]
  },
  {
    phaseNumber: 8,
    title: 'Phase 8 — Compliance & Cost',
    description: 'Bake in controls and cost guardrails.',
    icon: 'red' as const,
    iconSvg: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6v12M6 12h12"/>',
    bullets: [
      'Evidence packs: lineage, versions, approvals',
      'Retention/consent tags, privacy reviews',
      'Budgets & auto-throttle to prevent runaways'
    ]
  }
]

const sectionPhases = computed(() => {
  const ranges = {
    foundation: [0, 1, 2],
    development: [3, 4, 5],
    maturity: [6, 7, 8]
  }
  const phaseNumbers = ranges[props.section]
  return allPhases.filter(p => phaseNumbers.includes(p.phaseNumber))
})
</script>
