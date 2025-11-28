<template>
  <SlideContainer variant="subtle">
    <SlideHeader title="Making AI Part of LedgerRun's DNA" size="lg" compact />
    
    <div class="flex-1 flex items-center px-6 py-2">
      <div class="grid grid-cols-2 gap-2 w-full">
          <!-- Practice Responsible Innovation -->
          <ContentCard border-color="emerald" padding="sm" :compact="true">
            <div class="flex items-center gap-2 mb-1">
              <IconContainer variant="emerald" size="sm">
                <svg class="w-3 h-3 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />
                </svg>
              </IconContainer>
              <h3 class="text-sm font-bold text-white">Practice Responsible Innovation</h3>
            </div>
            <p class="text-xs text-slate-300">Establish simple principles: human-in-loop, transparency, auditability. Create a shared "AI Code of Conduct" visible to all teams.</p>
          </ContentCard>

          <!-- Anchor in Customer Value -->
          <ContentCard border-color="blue" padding="sm" :compact="true">
            <div class="flex items-center gap-2 mb-1">
              <IconContainer variant="blue" size="sm">
                <svg class="w-3 h-3 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z" />
                </svg>
              </IconContainer>
              <h3 class="text-sm font-bold text-white">Anchor in Customer Value</h3>
            </div>
            <p class="text-xs text-slate-300">Measure AI success by customer outcomes—shorter study startup times, fewer errors, clearer contracts. Shift language from "AI features" to "AI-powered outcomes."</p>
          </ContentCard>

          <!-- Build AI Literacy -->
          <ContentCard border-color="amber" padding="sm" :compact="true">
            <div class="flex items-center gap-2 mb-1">
              <IconContainer variant="amber" size="sm">
                <svg class="w-3 h-3 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
                </svg>
              </IconContainer>
              <h3 class="text-sm font-bold text-white">Build AI Literacy</h3>
            </div>
            <p class="text-xs text-slate-300">AI Literacy should be mandatory for Product and Engineering leaders. Offer short internal learning sprints on prompt design and basic model behavior. Pair engineers with domain experts to co-create prototypes.</p>
          </ContentCard>

          <!-- Normalize Experimentation -->
          <ContentCard border-color="blue" padding="sm" :compact="true">
            <div class="flex items-center gap-2 mb-1">
              <IconContainer variant="blue" size="sm">
                <svg class="w-3 h-3 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19.428 15.428a2 2 0 00-1.022-.547l-2.387-.477a6 6 0 00-3.86.517l-.318.158a6 6 0 01-3.86.517L6.05 15.21a2 2 0 00-1.806.547M8 4h8l-1 1v5.172a2 2 0 00.586 1.414l5 5c1.26 1.26.367 3.414-1.415 3.414H4.828c-1.782 0-2.674-2.154-1.414-3.414l5-5A2 2 0 009 10.172V5L8 4z" />
                </svg>
              </IconContainer>
              <h3 class="text-sm font-bold text-white">Normalize Experimentation</h3>
            </div>
            <p class="text-xs text-slate-300">Encourage everyone to ask, "Could AI make this workflow faster or clearer?" Reward learnings, not just launches; celebrate experiments that teach something useful.</p>
          </ContentCard>

          <!-- Note: Acknowledge AI Skepticism -->
          <div class="col-span-2">
            <ContentCard variant="highlight" border-color="slate" padding="sm" :compact="true">
              <h3 class="text-sm font-semibold text-white mb-1">Acknowledge Skepticism; Don’t Force It</h3>
              <p class="text-xs text-slate-300">
                AI skepticism is real—especially among software engineers. The best results come from inviting engineers to go deep on AI code generation tooling and
                expanding their mindset toward solving customer problems first, not forcing adoption. Getting the Chapter right is critical to success.
              </p>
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
import IconContainer from './shared/IconContainer.vue'
</script>

