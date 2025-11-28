<template>
  <div class="slidev-layout two-cols-layout h-full w-full relative overflow-hidden">
    <!-- Gradient background -->
    <div class="absolute inset-0 bg-gradient-to-br from-slate-900 via-slate-800 to-slate-900"></div>
    
    <!-- Subtle background pattern -->
    <div class="absolute inset-0 opacity-5">
      <div class="absolute top-0 right-0 w-96 h-96 bg-blue-500 rounded-full blur-3xl"></div>
      <div class="absolute bottom-0 left-0 w-96 h-96 bg-emerald-500 rounded-full blur-3xl"></div>
    </div>

    <!-- Content -->
    <div class="relative z-10 h-full flex flex-col px-12 py-10">
      <!-- Optional header -->
      <div v-if="$frontmatter.title" class="mb-8">
        <h1 class="text-3xl font-bold bg-gradient-to-r from-white to-slate-300 bg-clip-text text-transparent">
          {{ $frontmatter.title }}
        </h1>
        <div class="w-20 h-0.5 bg-gradient-to-r from-blue-500 to-emerald-500 mt-2 rounded-full"></div>
      </div>

      <!-- Two columns grid -->
      <div class="flex-1 grid grid-cols-2 gap-8">
        <!-- Left column -->
        <div class="flex flex-col">
          <div v-if="$frontmatter.leftTitle" class="mb-4">
            <h2 class="text-xl font-bold text-white">{{ $frontmatter.leftTitle }}</h2>
          </div>
          <div class="flex-1 bg-slate-800/50 backdrop-blur-sm rounded-xl p-6 border border-slate-700/50">
            <slot name="left">
              <slot />
            </slot>
          </div>
        </div>

        <!-- Right column -->
        <div class="flex flex-col">
          <div v-if="$frontmatter.rightTitle" class="mb-4">
            <h2 class="text-xl font-bold text-white">{{ $frontmatter.rightTitle }}</h2>
          </div>
          <div class="flex-1 bg-slate-800/50 backdrop-blur-sm rounded-xl p-6 border border-slate-700/50">
            <slot name="right" />
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.two-cols-layout {
  color: var(--clr-text-primary);
  font-family: var(--font-body);
}

.two-cols-layout h3 {
  color: var(--clr-text-primary);
  font-size: 1.125rem;
  font-weight: 600;
  margin-bottom: 1rem;
}

.two-cols-layout p, .two-cols-layout li {
  color: var(--clr-text-secondary);
  line-height: 1.6;
}
</style>

