<template>
  <SlideContainer variant="subtle">
    <SlideHeader title="Retaining & Upskilling Talent in a Rapidly Evolving Field" size="lg" compact />

    <!-- Framing line -->
    <div class="px-8 -mt-1 mb-2">
      <p class="text-[10px] text-slate-300 italic">
        Top engineers stay where they learn fast, ship impact, and see a future for themselves.
      </p>
    </div>

    <div class="flex-1 overflow-y-auto px-8 pb-4">
      <div class="grid grid-cols-2 gap-3">
        <!-- Visible Impact & Ownership -->
        <ContentCard border-color="emerald" padding="sm" :compact="true">
          <div class="flex items-center gap-2 mb-2">
            <IconContainer variant="emerald" size="sm">
              <svg class="w-3 h-3 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7h8m0 0v8m0-8l-8 8-4-4-6 6" />
              </svg>
            </IconContainer>
            <h3 class="text-sm font-bold text-white">Visible Impact & Ownership</h3>
          </div>
          <p class="text-xs text-slate-300">
            Align teams to customer/product outcomes and ship frequently. Give end-to-end ownership of deliverables and
            showcase wins in org-wide demos—so work feels meaningful and talent sees their impact.
          </p>
        </ContentCard>

        <!-- Continuous Learning Culture -->
        <ContentCard border-color="blue" padding="sm" :compact="true">
          <div class="flex items-center gap-2 mb-2">
            <IconContainer variant="blue" size="sm">
              <svg class="w-3 h-3 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />
              </svg>
            </IconContainer>
            <h3 class="text-sm font-bold text-white">Continuous Learning Culture</h3>
          </div>
          <p class="text-xs text-slate-300">
            Treat learning as a performance multiplier: funded budgets, internal tech talks, hack weeks, and Chapter
            deep-dives that track to business needs—so the org adapts faster than the market changes.
          </p>
        </ContentCard>

        <!-- Structured Growth & Mentorship -->
        <ContentCard border-color="amber" padding="sm" :compact="true">
          <div class="flex items-center gap-2 mb-2">
            <IconContainer variant="amber" size="sm">
              <svg class="w-3 h-3 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
              </svg>
            </IconContainer>
            <h3 class="text-sm font-bold text-white">Structured Growth & Mentorship</h3>
          </div>
          <p class="text-xs text-slate-300">
            Clear ladders (IC → Tech Lead → Architect/Manager), formal mentorship, rotation opportunities, and exposure
            to design/stakeholder work—so growth pathways replace attrition risk.
          </p>
        </ContentCard>

        <!-- Modern Tooling & Flexibility -->
        <ContentCard border-color="blue" padding="sm" :compact="true">
          <div class="flex items-center gap-2 mb-2">
            <IconContainer variant="blue" size="sm">
              <svg class="w-3 h-3 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4M7.835 4.697a3.42 3.42 0 001.946-.806 3.42 3.42 0 014.438 0 3.42 3.42 0 001.946.806 3.42 3.42 0 013.138 3.138 3.42 3.42 0 00.806 1.946 3.42 3.42 0 010 4.438 3.42 3.42 0 00-.806 1.946 3.42 3.42 0 01-3.138 3.138 3.42 3.42 0 00-1.946.806 3.42 3.42 0 01-4.438 0 3.42 3.42 0 00-1.946-.806 3.42 3.42 0 01-3.138-3.138 3.42 3.42 0 00-.806-1.946 3.42 3.42 0 010-4.438 3.42 3.42 0 00.806-1.946 3.42 3.42 0 013.138-3.138z" />
              </svg>
            </IconContainer>
            <h3 class="text-sm font-bold text-white">Modern Tooling & Flexibility</h3>
          </div>
          <p class="text-xs text-slate-300">
            Strong developer experience (fast CI/CD, stable infra, autonomy in tools), hybrid work, async collaboration, and
            data-informed engagement checks—so engineers spend time creating value, not fighting friction.
          </p>
        </ContentCard>
      </div>
    </div>

    <SlideFooter accent-color="emerald">
      <p class="text-sm font-semibold text-white">
        Retention isn’t bought — it’s earned through learning, ownership, and impact. Upskilling keeps velocity high as technology evolves.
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