<template>
  <SlideContainer variant="subtle">
    <SlideHeader title="The Competitive Threat" size="lg" compact />
    
    <div class="flex-1 flex items-center px-4 py-1"> 
      <div class="flex flex-col gap-1 w-full">
        <!-- Race is On Section with Integrated Table -->
        <ContentCard :hover="false" padding="sm">
          <!-- Header Statement -->
          <div class="px-0.5 py-0">
            <p class="text-[7.5px] leading-[1.1] text-slate-200 my-0.5">
              The race is on to build AI-driven healthcare operations. Established RCM giants and new AI entrants are collapsing documentation, contracting, and payments into intelligent, automated platforms.
            </p>
          </div>
          
          <!-- Competitor Table -->
          <table class="w-full text-[6px] border-collapse">
            <thead>
              <tr class="bg-slate-900/50 border-b border-slate-700/50">
                <th class="text-left px-1 py-0 font-bold text-blue-400 leading-[1.2]">Category</th>
                <th class="text-left px-1 py-0 font-bold text-blue-400 leading-[1.2]">Who Fits</th>
                <th class="text-left px-1 py-0 font-bold text-blue-400 leading-[1.2]">Why It Matters for LedgerRun</th>
              </tr>
            </thead>
            <tbody class="text-slate-300">
              <tr class="border-b border-slate-700/30">
                <td class="px-1 py-0 font-semibold text-white leading-[1.2]">Direct / Adjacent</td>
                <td class="px-1 py-0 leading-[1.2]">IQVIA, Waystar + Iodine, R1 RCM + Phare / Palantir, CodaMetrix</td>
                <td class="px-1 py-0 leading-[1.2]">Competing on automated financial accuracy, speed, and audit compliance.</td>
              </tr>
              <tr class="border-b border-slate-700/30">
                <td class="px-1 py-0 font-semibold text-white leading-[1.2]">Emerging / Indirect</td>
                <td class="px-1 py-0 leading-[1.2]">SmarterDx, Ntracts × DocJuris, Nym Health</td>
                <td class="px-1 py-0 leading-[1.2]">Validating demand for explainable AI in contracts and coding.</td>
              </tr>
            </tbody>
          </table>
        </ContentCard>

        <!-- Threat Cards - 3 columns -->
        <div class="grid grid-cols-3 gap-1.5">
          <!-- 1. Healthcare Adoption -->
          <ContentCard :hover="true" padding="sm">
            <div class="flex flex-col gap-1">
              <div class="flex items-center gap-1.5">
                <IconContainer variant="blue" size="md">
                  <svg class="w-3 h-3 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 8h10M7 12h6m-9 6h14a2 2 0 002-2V6a2 2 0 00-2-2H4a2 2 0 00-2 2v10a2 2 0 002 2z" />
                  </svg>
                </IconContainer>
                <h3 class="!text-[9px] font-bold text-white leading-tight">Healthcare Adoption</h3>
              </div>
              <ul class="space-y-0.5 text-[8px] text-slate-300 leading-tight list-none">
                <li><span class="text-white font-semibold">Governance:</span> Large investments within healthcare orgs to establish AI governance and compliance bodies.</li>
                <li><span class="text-white font-semibold">Rising Expectations:</span> As adoption increases users expect enterprise software to be AI-smart and easy to use.</li>
              </ul>
            </div>
          </ContentCard>

          <!-- 2. IQVIA – Clinical Trial Financial Suite (2025) -->
          <ContentCard border-color="amber" :hover="true" padding="sm">
            <div class="flex flex-col gap-1">
              <div class="flex items-center gap-1.5">
                <IconContainer variant="emerald" size="md">
                  <svg class="w-3 h-3 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6v6l4 2m6-2a10 10 0 11-20 0 10 10 0 0120 0z" />
                  </svg>
                </IconContainer>
                <h3 class="!text-[9px] font-bold text-white leading-tight">IQVIA – Trial Finance Suite</h3>
              </div>
              <div class="mt-0.5">
                <span class="inline-flex items-center gap-1 px-1.5 py-0.5 rounded-full bg-amber-500/15 border border-amber-400/30 text-[8px] text-amber-200 font-semibold">
                  Emerging Competitor
                </span>
              </div>
              <p class="text-[8px] text-slate-300 leading-tight">
                Agentic AI unifies budgeting, contracting, and site payments; large-scale rollout in clinical trial finance. Emerging competitor to LedgerRun.
                <a href="https://www.iqvia.com/newsroom/2025/06/iqvia-launches-new-ai-agents-for-life-sciences-and-healthcare" target="_blank" class="text-blue-400 underline">IQVIA press release</a>
              </p>
            </div>
          </ContentCard>

          <!-- 3. Competition -->
          <ContentCard border-color="red" :hover="true" variant="gradient" padding="sm">
            <div class="flex flex-col gap-1">
              <div class="flex items-center gap-1.5">
                <IconContainer variant="red" size="md">
                  <svg class="w-3 h-3 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z" />
                  </svg>
                </IconContainer>
                <h3 class="!text-[9px] font-bold text-white leading-tight">Competition</h3>
              </div>
              <ul class="space-y-0.5 text-[8px] text-slate-300 leading-tight">
                <li><span class="text-white font-semibold">Ease & Intelligence:</span> Simpler, more intuitive, AI‑infused product.</li>
                <li><span class="text-white font-semibold">Speed to Market:</span> Rapid feature delivery via generative tools and pre‑trained models.</li>
                <li><span class="text-white font-semibold">Cost Advantage:</span> Internal AI builds features cheaper/faster, compressing margins.</li>
              </ul>
            </div>
          </ContentCard>
        </div>
      </div>
    </div>

    <SlideFooter accent-color="blue">
      <p class="text-xs font-semibold text-white leading-tight">
        <span class="text-blue-300">LedgerRun's moat =</span> Relationships + Proprietary Contracting + Clinical-Financial Data.
        The window for differentiation narrows — but our domain data and years of relationships gives us a unique edge if we act now.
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
