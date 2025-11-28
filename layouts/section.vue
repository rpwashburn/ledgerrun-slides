<template>
  <div class="slidev-layout section-layout h-full w-full relative overflow-hidden flex items-center justify-center">
    <!-- Dark background -->
    <div class="absolute inset-0 bg-gradient-to-br from-slate-950 via-slate-900 to-slate-950"></div>
    
    <!-- Minimal decorative elements -->
    <div class="absolute inset-0 opacity-10">
      <div class="absolute top-1/4 right-1/4 w-64 h-64 bg-blue-500 rounded-full blur-3xl"></div>
      <div class="absolute bottom-1/4 left-1/4 w-64 h-64 bg-cyan-500 rounded-full blur-3xl"></div>
    </div>

    <!-- Content -->
    <div class="relative z-10 text-center px-16 max-w-5xl">
      <div v-if="$frontmatter.sectionNumber" class="text-cyan-400 text-sm uppercase tracking-widest mb-4 font-semibold">
        {{ $frontmatter.sectionNumber }}
      </div>
      
      <h1 class="text-6xl font-bold mb-6 bg-gradient-to-r from-white via-slate-200 to-slate-400 bg-clip-text text-transparent leading-tight">
        <slot />
      </h1>
      
      <div v-if="$frontmatter.subtitle" class="text-2xl text-slate-400 max-w-3xl mx-auto leading-relaxed">
        {{ $frontmatter.subtitle }}
      </div>

      <!-- Decorative accent line -->
      <div class="mt-12 flex justify-center">
        <div class="w-32 h-1 bg-gradient-to-r from-transparent via-cyan-500 to-transparent rounded-full"></div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.section-layout {
  font-family: var(--font-display);
}

.section-layout h1 {
  font-family: var(--font-display);
  letter-spacing: -0.02em;
}
</style>

