<template>
  <div class="absolute inset-0 flex flex-col bg-gradient-to-br from-slate-900 via-slate-800 to-slate-900 text-white">
    <!-- Subtle background pattern -->
    <div class="absolute inset-0 opacity-5 pointer-events-none">
      <div class="absolute top-0 right-0 w-80 h-80 bg-blue-500 rounded-full blur-3xl"></div>
      <div class="absolute bottom-0 left-0 w-80 h-80 bg-emerald-500 rounded-full blur-3xl"></div>
    </div>

    <!-- Content wrapper -->
    <div class="relative z-10 flex flex-col h-full max-h-full">
      <!-- Header (kept consistent) -->
      <div class="flex-shrink-0 pt-4 pb-2 px-10">
        <h1 class="text-2xl font-bold bg-gradient-to-r from-white to-slate-300 bg-clip-text text-transparent">
          Defining AI for LedgerRun
        </h1>
        <div class="w-16 h-0.5 bg-gradient-to-r from-blue-500 to-emerald-500 mt-1.5 rounded-full"></div>
      </div>

      <!-- Main content -->
      <div class="flex-1 overflow-y-auto px-5 pb-1">
        <div class="flex flex-col gap-1">

          <!-- Capability cards (4 across, compact) -->
          <div class="grid grid-cols-4 gap-1.5">
            <!-- Agentic AI -->
            <div class="bg-slate-800/50 backdrop-blur-sm rounded-lg p-1.5 border border-slate-700/50 hover:border-blue-500/50 transition-all">
              <div class="flex items-center gap-1.5 mb-1">
                <div class="w-5 h-5 rounded-md bg-gradient-to-br from-blue-500 to-blue-600 flex items-center justify-center">
                  <svg class="w-3 h-3 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z" />
                  </svg>
                </div>
                <h3 class="!text-[10px] font-bold text-white leading-tight">Agentic AI</h3>
              </div>
              <p class="text-[8px] text-slate-300 leading-tight">
                Automates end-to-end workflows across systems with built-in guardrails and human oversight.
              </p>
              <div class="mt-1 flex flex-wrap gap-1">
                <span class="inline-flex items-center px-1.5 py-0.5 rounded-full bg-blue-500/10 border border-blue-400/30 text-[8px] text-blue-200">
                  LR: AI copilot for ingesting email invoices and flagging for review
                </span>
                <span class="inline-flex items-center px-1.5 py-0.5 rounded-full bg-slate-700/40 border border-slate-600/50 text-[8px] text-slate-200">
                  Old: workflow automation & rules engines
                </span>
              </div>
            </div>

            <!-- Predictive AI / ML -->
            <div class="bg-slate-800/50 backdrop-blur-sm rounded-lg p-1.5 border border-slate-700/50 hover:border-emerald-500/50 transition-all">
              <div class="flex items-center gap-1.5 mb-1">
                <div class="w-5 h-5 rounded-md bg-gradient-to-br from-emerald-500 to-emerald-600 flex items-center justify-center">
                  <svg class="w-3 h-3 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6m6 0a2 2 0 002 2h2a2 2 0 002-2V9a2 2 0 012-2h2a2 2 0 012 2v10" />
                  </svg>
                </div>
                <h3 class="!text-[10px] font-bold text-white leading-tight">Predictive AI / ML</h3>
              </div>
              <p class="text-[8px] text-slate-300 leading-tight">
                Uses historical data to <span class="text-white">forecast outcomes</span> and surface risks early.
              </p>
              <div class="mt-1 flex flex-wrap gap-1">
                <span class="inline-flex items-center px-1.5 py-0.5 rounded-full bg-emerald-500/10 border border-emerald-400/30 text-[8px] text-emerald-200">
                  LR: predict site/visit cost variance → auto-route to finance
                </span>
                <span class="inline-flex items-center px-1.5 py-0.5 rounded-full bg-slate-700/40 border border-slate-600/50 text-[8px] text-slate-200">
                  Old: statistical forecasting & anomaly detection
                </span>
              </div>
            </div>

            <!-- Generative Textual AI -->
            <div class="bg-slate-800/50 backdrop-blur-sm rounded-lg p-1.5 border border-slate-700/50 hover:border-blue-500/50 transition-all">
              <div class="flex items-center gap-1.5 mb-1">
                <div class="w-5 h-5 rounded-md bg-gradient-to-br from-blue-500 to-blue-600 flex items-center justify-center">
                  <svg class="w-3 h-3 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5M19.586 5.586a2 2 0 112.828 2.828L11.828 19H9v-2.828l10.586-10.586z" />
                  </svg>
                </div>
                <h3 class="!text-[10px] font-bold text-white leading-tight">Generative Text</h3>
              </div>
              <p class="text-[8px] text-slate-300 leading-tight">
                Produces compliant <span class="text-white">drafts, summaries, and communications</span> in seconds.
              </p>
              <div class="mt-1 flex flex-wrap gap-1">
                <span class="inline-flex items-center px-1.5 py-0.5 rounded-full bg-blue-500/10 border border-blue-400/30 text-[8px] text-blue-200">
                  LR: Summarize issues or draft sponsor-aligned fallback clauses for contracts
                </span>
                <span class="inline-flex items-center px-1.5 py-0.5 rounded-full bg-slate-700/40 border border-slate-600/50 text-[8px] text-slate-200">
                  Old: template & rule-based generation
                </span>
              </div>
            </div>

            <!-- Generative Assisted NLP -->
            <div class="bg-slate-800/50 backdrop-blur-sm rounded-lg p-1.5 border border-slate-700/50 hover:border-emerald-500/50 transition-all">
              <div class="flex items-center gap-1.5 mb-1">
                <div class="w-5 h-5 rounded-md bg-gradient-to-br from-emerald-500 to-emerald-600 flex items-center justify-center">
                  <svg class="w-3 h-3 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 7v10c0 2.21 3.582 4 8 4s8-1.79 8-4V7M4 7c0 2.21 3.582 4 8 4s8-1.79 8-4M4 7c0-2.21 3.582-4 8-4s8 1.79 8 4" />
                  </svg>
                </div>
                <h3 class="!text-[10px] font-bold text-white leading-tight">Generative Assisted NLP</h3>
              </div>
              <p class="text-[8px] text-slate-300 leading-tight">
                Converts complex documents into <span class="text-white">structured, system-ready data</span>.
              </p>
              <div class="mt-1 flex flex-wrap gap-1">
                <span class="inline-flex items-center px-1.5 py-0.5 rounded-full bg-emerald-500/10 border border-emerald-400/30 text-[8px] text-emerald-200">
                  LR: pre-populate site budgets from protocol schedule and EDC exports
                </span>
                <span class="inline-flex items-center px-1.5 py-0.5 rounded-full bg-slate-700/40 border border-slate-600/50 text-[8px] text-slate-200">
                  Old: NLP + OCR + schema mapping
                </span>
              </div>
            </div>
          </div>

          <!-- Divider between definitions and table -->
          <div class="mt-1 mb-1">
            <div class="h-px bg-gradient-to-r from-transparent via-slate-600/30 to-transparent"></div>
          </div>

          <!-- Compact tradeoff table (pricing-style) -->
          <div class="mt-2">
            <div class="grid grid-cols-4 gap-x-1">
              <!-- Header row -->
              <div></div>
              <div class="rounded-t-md p-1 text-center bg-slate-800/70 border border-slate-700/60 text-[8px] font-bold text-white">Out of the Box</div>
              <div class="rounded-t-md p-1.5 text-center bg-emerald-400/85 border border-emerald-500 text-[8.5px] font-extrabold text-slate-900 shadow-md shadow-emerald-500/30 ring-1 ring-emerald-400">Fine‑Tuning / Augmenting</div>
              <div class="rounded-t-md p-1 text-center bg-slate-800/70 border border-slate-700/60 text-[8px] font-bold text-white">From Scratch</div>

              <!-- Row: Complexity -->
              <div class="bg-slate-100/90 text-slate-900 border border-slate-300 px-1.5 py-1 text-[8px] font-semibold">Complexity</div>
              <div class="bg-white text-slate-900 border border-slate-200 px-1.5 py-1 text-[8px] font-semibold text-center">Low</div>
              <div class="bg-emerald-50/90 text-slate-900 border border-emerald-200 px-1.5 py-1 text-[8px] font-bold text-center">Medium</div>
              <div class="bg-white text-slate-900 border border-slate-200 px-1.5 py-1 text-[8px] font-semibold text-center">High</div>

              <!-- Row: Differentiation -->
              <div class="bg-slate-100/90 text-slate-900 border border-slate-300 px-1.5 py-1 text-[8px] font-semibold">Differentiation</div>
              <div class="bg-white text-slate-900 border border-slate-200 px-1.5 py-1 text-[8px] font-bold text-center">Low</div>
              <div class="bg-emerald-50/90 text-slate-900 border border-emerald-200 px-1.5 py-1 text-[8px] font-bold text-center">High</div>
              <div class="bg-white text-slate-900 border border-slate-200 px-1.5 py-1 text-[8px] font-bold text-center">Very High</div>

              <!-- Row: Hallucination Risk -->
              <div class="bg-slate-100/90 text-slate-900 border border-slate-300 px-1.5 py-1 text-[8px] font-semibold">Hallucination Risk</div>
              <div class="bg-white text-slate-900 border border-slate-200 px-1.5 py-1 text-[8px] font-bold text-center">High</div>
              <div class="bg-emerald-50/90 text-slate-900 border border-emerald-200 px-1.5 py-1 text-[8px] font-bold text-center">Low</div>
              <div class="bg-white text-slate-900 border border-slate-200 px-1.5 py-1 text-[8px] font-bold text-center">Low</div>

              <!-- Row: Time to Value -->
              <div class="bg-slate-100/90 text-slate-900 border border-slate-300 px-1.5 py-1 text-[8px] font-semibold">Time to Value</div>
              <div class="bg-white text-slate-900 border border-slate-200 px-1.5 py-1 text-[8px] font-bold text-center">Weeks</div>
              <div class="bg-emerald-50/90 text-slate-900 border border-emerald-200 px-1.5 py-1 text-[8px] font-bold text-center">Months</div>
              <div class="bg-white text-slate-900 border border-slate-200 px-1.5 py-1 text-[8px] font-bold text-center">Quarters – Years</div>
            </div>
          </div>
        </div>
      </div>

      <!-- Footer (kept consistent) -->
      <div class="flex-shrink-0 relative">
        <div class="absolute inset-0 bg-gradient-to-r from-blue-500/20 via-emerald-500/20 to-blue-500/20 backdrop-blur-sm"></div>
        <div class="relative px-10 py-3 border-t border-blue-500/30">
          <p class="text-sm font-semibold leading-snug text-white">
            These techniques aren’t new — what’s changed is speed, scale, and accessibility. Modern AI is commoditized; Leverage Fine-Tuning and Augment LLMs with your own data to get the best of both worlds.
          </p>
        </div>
      </div>
    </div>
  </div>
</template>