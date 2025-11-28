<template>
  <SlideContainer variant="subtle">
    <SlideHeader 
      title="AI Product Strategy" 
      :show-underline="true"
    />
    
    <div class="flex-1 overflow-y-auto px-6 pb-2">
      <!-- Two Stances Side by Side -->
      <div class="grid grid-cols-2 gap-3">
        <!-- Stance 1: Existing Products - Embed AI -->
        <ContentCard variant="gradient" border-color="blue">
          <div class="space-y-1">
            <div>
              <h2 class="text-xs font-bold text-white leading-none flex items-center gap-1.5 mb-0.5">
                <span class="text-[8px] font-semibold text-white bg-gradient-to-r from-blue-500/60 to-emerald-500/60 px-1.5 py-0.5 rounded-full border border-blue-500/40">Start here</span>
                Existing Products
              </h2>
              <p class="text-[8px] text-emerald-400 font-semibold leading-none">Learning a new capability in an existing product is easier than building a new product from scratch.</p>
            </div>

            <div class="space-y-1">
              <div>
                <h3 class="text-[9px] font-bold text-white mb-0.5">Strategy</h3>
                <p class="text-[8px] text-slate-300 leading-tight">
                  AI embedded directly into workflows. Users benefit without separate tools. Market as "AI-enabled" when it improves workflows. Emphasize outcomes.
                </p>
              </div>

              <div>
                <h3 class="text-[9px] font-bold text-white mb-0.5">Assumptions</h3>
                  <ul class="space-y-0.5 text-[8px] text-slate-300 list-none pl-0">
                  <li class="pl-2"><span class="font-semibold text-white">Tech debt is manageable:</span> the core architecture can accept AI without major refactors.</li>
                  <li class="pl-2"><span class="font-semibold text-white">Data is accessible and clean enough:  </span> to train or fine-tune models that add measurable value.</li>
                  <li class="pl-2"><span class="font-semibold text-white">Go-to-market readiness:</span> marketing, pricing, and CS teams can explain "AI-enabled" value clearly without a full re-launch.</li>
                </ul>
              </div>
            </div>
          </div>
        </ContentCard>

        <!-- Right Card: New Products - Assessment & Launch -->
<ContentCard variant="highlight" border-color="emerald">
  <div class="space-y-1">
    <div>
      <h2 class="text-xs font-bold text-white leading-none mb-0.5">New Product Opportunities</h2>
      <p class="text-[8px] text-emerald-400 font-semibold leading-none">
        AI is added as a core capability from the start, but isn't the reason for the product.
      </p>
    </div>

    <div class="space-y-1">
      <div>
        <h3 class="text-[9px] font-bold text-white mb-0.5">Strategy</h3>
        <p class="text-[8px] text-slate-300 leading-tight">
          New products exist to solve new problems or open new revenue lines. 
          Start from market pain, not technology curiosity.
        </p>
      </div>

      <div>
        <h3 class="text-[9px] font-bold text-white mb-0.5">Assessment Framework</h3>
        <ul class="space-y-0.5 text-[8px] text-slate-300 list-none pl-0">
          <li class="pl-2">
            <span class="font-semibold text-white">Problem Discovery:</span> quantify pain, unmet jobs, and urgency in target market.
          </li>
          <li class="pl-2">
            <span class="font-semibold text-white">Market Validation:</span> test buyer willingness, TAM/SAM sizing, and differentiation.
          </li>
          <li class="pl-2">
            <span class="font-semibold text-white">Solution Definition:</span> prototype fast, measure adoption signal, refine scope.
          </li>
          <li class="pl-2">
            <span class="font-semibold text-white">Launch Discipline:</span> set success metrics, pilot with lighthouse customers, define GTM and pricing.
          </li>
        </ul>
      </div>
    </div>
  </div>
</ContentCard>
      </div>
    </div>
    
    <SlideFooter>
      <span class="text-white font-semibold">Embed AI in existing products, build AI-first for new ones</span>
    </SlideFooter>
  </SlideContainer>
</template>

<script setup lang="ts">
import SlideContainer from './shared/SlideContainer.vue'
import SlideHeader from './shared/SlideHeader.vue'
import SlideFooter from './shared/SlideFooter.vue'
import ContentCard from './shared/ContentCard.vue'
</script>
