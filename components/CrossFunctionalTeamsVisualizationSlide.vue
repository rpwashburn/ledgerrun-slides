<template>
  <SlideContainer variant="subtle">
    <SlideHeader title="Cross-Functional Teams + Chapters" size="lg" compact />
    
    <div class="flex-1 flex items-center px-6 py-2">
      <div class="w-full space-y-2">
        <ContentCard variant="accent" border-color="blue" padding="sm" :hover="false">
          <p class="text-[10px] text-white text-center leading-tight">
            Teams need to be able to operate autonomously and deliver value to customers efficiently; Chapters share knowledge and standards/governance across teams. 
          </p>
        </ContentCard>

        <!-- Visual representation -->
        <div class="space-y-3">
          <!-- Teams row -->
          <div class="grid grid-cols-4 gap-2">
            <ContentCard padding="sm" border-color="blue">
              <h3 class="text-xs font-bold text-white mb-1 text-center">Lilly Launch</h3>
              <div class="space-y-0.5 text-[8px] text-slate-300 text-center">
                <div class="flex items-center justify-center gap-1">
                  <div class="w-1.5 h-1.5 rounded-full bg-blue-500"></div>
                  <span>Product Manager</span>
                </div>
                <div class="flex items-center justify-center gap-1">
                  <div class="w-1.5 h-1.5 rounded-full bg-emerald-500"></div>
                  <span>Backend Engineer</span>
                </div>
                <div class="flex items-center justify-center gap-1">
                  <div class="w-1.5 h-1.5 rounded-full bg-amber-500"></div>
                  <span>Frontend Engineer</span>
                </div>
                <div class="flex items-center justify-center gap-1">
                  <div class="w-1.5 h-1.5 rounded-full bg-purple-500"></div>
                  <span>QA Engineer</span>
                </div>
              </div>
            </ContentCard>

            <ContentCard padding="sm" border-color="blue">
              <h3 class="text-xs font-bold text-white mb-1 text-center">Pfizer Launch</h3>
              <div class="space-y-0.5 text-[8px] text-slate-300 text-center">
                <div class="flex items-center justify-center gap-1">
                  <div class="w-1.5 h-1.5 rounded-full bg-blue-500"></div>
                  <span>Product Manager</span>
                </div>
                <div class="flex items-center justify-center gap-1">
                  <div class="w-1.5 h-1.5 rounded-full bg-emerald-500"></div>
                  <span>Backend Engineer</span>
                </div>
                <div class="flex items-center justify-center gap-1">
                  <div class="w-1.5 h-1.5 rounded-full bg-amber-500"></div>
                  <span>Frontend Engineer</span>
                </div>
                <div class="flex items-center justify-center gap-1">
                  <div class="w-1.5 h-1.5 rounded-full bg-purple-500"></div>
                  <span>QA Engineer</span>
                </div>
              </div>
            </ContentCard>

            <ContentCard padding="sm" border-color="blue">
              <h3 class="text-xs font-bold text-white mb-1 text-center">Contracts</h3>
              <div class="space-y-0.5 text-[8px] text-slate-300 text-center">
                <div class="flex items-center justify-center gap-1">
                  <div class="w-1.5 h-1.5 rounded-full bg-blue-500"></div>
                  <span>Product Manager</span>
                </div>
                <div class="flex items-center justify-center gap-1">
                  <div class="w-1.5 h-1.5 rounded-full bg-emerald-500"></div>
                  <span>Backend Engineer</span>
                </div>
                <div class="flex items-center justify-center gap-1">
                  <div class="w-1.5 h-1.5 rounded-full bg-amber-500"></div>
                  <span>Frontend Engineer</span>
                </div>
                <div class="flex items-center justify-center gap-1">
                  <div class="w-1.5 h-1.5 rounded-full bg-purple-500"></div>
                  <span>QA Engineer</span>
                </div>
              </div>
            </ContentCard>

            <ContentCard padding="sm" border-color="blue">
              <h3 class="text-xs font-bold text-white mb-1 text-center">Core Platform</h3>
              <div class="space-y-0.5 text-[8px] text-slate-300 text-center">
                <div class="flex items-center justify-center gap-1">
                  <div class="w-1.5 h-1.5 rounded-full bg-blue-500"></div>
                  <span>Product Manager</span>
                </div>
                <div class="flex items-center justify-center gap-1">
                  <div class="w-1.5 h-1.5 rounded-full bg-emerald-500"></div>
                  <span>Backend Engineer</span>
                </div>
                <div class="flex items-center justify-center gap-1">
                  <div class="w-1.5 h-1.5 rounded-full bg-amber-500"></div>
                  <span>Frontend Engineer</span>
                </div>
                <div class="flex items-center justify-center gap-1">
                  <div class="w-1.5 h-1.5 rounded-full bg-purple-500"></div>
                  <span>QA Engineer</span>
                </div>
              </div>
            </ContentCard>
          </div>

          <!-- Chapters running horizontally across teams -->
          <div class="space-y-1.5">
            <ContentCard variant="gradient" border-color="emerald" padding="sm">
              <div class="text-center">
                <div class="text-[8px] font-bold text-white leading-tight mb-0.5">Java Backend Chapter</div>
                <p class="text-[8px] text-slate-300">Standards, patterns, architecture reviews</p>
              </div>
            </ContentCard>

            <ContentCard variant="gradient" border-color="blue" padding="sm">
              <div class="text-center">
                <div class="text-[8px] font-bold text-white leading-tight mb-0.5">AI Chapter</div>
                <p class="text-[8px] text-slate-300">Model governance, prompt libraries, evaluation frameworks</p>
              </div>
            </ContentCard>

            <ContentCard variant="gradient" border-color="amber" padding="sm">
              <div class="text-center">
                <div class="text-[8px] font-bold text-white leading-tight mb-0.5">DevOps Chapter</div>
                <p class="text-[8px] text-slate-300">CI/CD pipelines, infrastructure, monitoring</p>
              </div>
            </ContentCard>
          </div>
        </div>
      </div>
    </div>
    
    <SlideFooter accent-color="emerald">
      <p class="text-sm font-semibold text-white">
        Teams deliver end-to-end; Chapters ensure consistency and knowledge sharing without blocking delivery
      </p>
    </SlideFooter>
  </SlideContainer>
</template>

<script setup lang="ts">
import SlideContainer from './shared/SlideContainer.vue'
import SlideHeader from './shared/SlideHeader.vue'
import SlideFooter from './shared/SlideFooter.vue'
import ContentCard from './shared/ContentCard.vue'
</script>

