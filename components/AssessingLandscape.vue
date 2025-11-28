<template>
  <div class="absolute inset-0 flex flex-col bg-gradient-to-br from-slate-900 via-slate-800 to-slate-900 text-white overflow-hidden">
    <!-- Subtle background pattern -->
    <div class="absolute inset-0 opacity-5">
      <div class="absolute top-0 right-0 w-96 h-96 bg-blue-500 rounded-full blur-3xl"></div>
      <div class="absolute bottom-0 left-0 w-96 h-96 bg-emerald-500 rounded-full blur-3xl"></div>
    </div>

    <!-- Content wrapper -->
    <div class="relative z-10 flex flex-col h-full">
      <!-- Header -->
      <div class="pt-3 pb-2 px-10">
        <h1 class="text-2xl font-bold text-balance bg-gradient-to-r from-white to-slate-300 bg-clip-text text-transparent">
          Assessing the Landscape
        </h1>
        <div class="w-16 h-0.5 bg-gradient-to-r from-blue-500 to-emerald-500 mt-1.5 rounded-full"></div>
      </div>

      <!-- Main content grid -->
      <div class="flex-1 px-8 pb-1">
        <div class="grid grid-cols-2 gap-2.5">
          <!-- Left column -->
          <div class="flex flex-col gap-2">
            <!-- Capital Allocation Card -->
            <div class="group bg-slate-800/50 backdrop-blur-sm rounded-xl p-2.5 border border-slate-700/50 hover:border-blue-500/50 transition-all duration-300">
              <div class="flex gap-2.5">
                <div class="w-10 h-10 rounded-lg bg-gradient-to-br from-blue-500 to-blue-600 flex items-center justify-center flex-shrink-0 shadow-lg shadow-blue-500/30">
                  <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
                  </svg>
                </div>
                <div class="flex-1">
                  <h3 class="text-sm font-bold mb-1 text-white">Capital Allocation</h3>
                  <p class="text-slate-300 text-xs leading-snug">
                    Massive acquisitions and funding prove the market is betting that AI will reshape healthcare ops → Healthcare Orgs are buying capability, not waiting to build
                  </p>
                </div>
              </div>
            </div>

            <!-- Rising User Expectations Card -->
            <div class="group bg-slate-800/50 backdrop-blur-sm rounded-xl p-2.5 border border-slate-700/50 hover:border-emerald-500/50 transition-all duration-300">
              <div class="flex gap-2.5">
                <div class="w-10 h-10 rounded-lg bg-gradient-to-br from-emerald-500 to-emerald-600 flex items-center justify-center flex-shrink-0 shadow-lg shadow-emerald-500/30">
                  <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7h8m0 0v8m0-8l-8 8-4-4-6 6" />
                  </svg>
                </div>
                <div class="flex-1">
                  <h3 class="text-sm font-bold mb-1 text-white">Rising User Expectations</h3>
                  <p class="text-slate-300 text-xs leading-snug">
                    As AI tools become integrated into other parts of the Healthcare stack, users will expect all enterprise software to feel equally capable and easy to use.
                  </p>
                </div>
              </div>
            </div>
          </div>

          <!-- Right column -->
          <div class="flex flex-col">
            <div class="group bg-slate-800/50 backdrop-blur-sm rounded-lg p-7 border border-slate-700/50 hover:border-amber-500/50 transition-all">
              <div class="flex gap-2.5">
                <div class="w-10 h-10 rounded-lg bg-gradient-to-br from-amber-500 to-orange-500 flex items-center justify-center flex-shrink-0 shadow-lg shadow-amber-500/30">
                  <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z" />
                  </svg>
                </div>
                <div class="flex-1">
                  <h3 class="text-sm font-bold mb-1 text-white">Competition</h3>
                  <ul class="space-y-1 list-none">
                    <li class="flex gap-1.5 items-baseline">
                      <div class="flex-1">
                        <span class="text-white font-semibold text-xs">Ease & Intelligence:</span>
                        <span class="text-slate-300 text-xs"> An incumbent or startup builds a simpler, more intuitive, AI-infused product.</span>
                      </div>
                    </li>
                    <li class="flex gap-1.5 items-baseline">
                      <div class="flex-1">
                        <span class="text-white font-semibold text-xs">Speed to Market:</span>
                        <span class="text-slate-300 text-xs"> New entrants can spin up features rapidly using generative tools and pre-trained models.</span>
                      </div>
                    </li>
                    <li class="flex gap-1.5 items-baseline">
                      <div class="flex-1">
                        <span class="text-white font-semibold text-xs">Cost Advantage:</span>
                        <span class="text-slate-300 text-xs"> Rivals use AI internally to build features cheaper and faster, compressing margins.</span>
                      </div>
                    </li>
                  </ul>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Footer callout -->
      <div class="relative mt-auto">
        <div class="absolute inset-0 bg-gradient-to-r from-amber-500/20 via-orange-500/20 to-amber-500/20 backdrop-blur-sm"></div>
        <div class="relative px-10 py-5 border-t border-amber-500/30">
          <div class="flex items-center gap-3">
            <div class="w-1 h-6 bg-gradient-to-b from-amber-400 to-orange-500 rounded-full"></div>
            <p class="text-xs font-semibold leading-tight text-white flex-1">
              <span class="text-amber-300">Relationships and Data Matter:</span> LedgerRun is well-positioned to compete in clinical trial operations, meeting customer needs.
            </p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
