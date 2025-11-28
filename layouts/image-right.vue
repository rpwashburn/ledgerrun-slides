<template>
  <div class="slidev-layout image-right-layout h-full w-full grid grid-cols-2 gap-0">
    <!-- Left side: Content -->
    <div class="flex flex-col justify-center px-16 py-12 bg-gradient-to-br from-slate-900 via-slate-800 to-slate-900 relative overflow-hidden">
      <!-- Subtle background pattern -->
      <div class="absolute inset-0 opacity-5">
        <div class="absolute top-0 left-0 w-96 h-96 bg-blue-500 rounded-full blur-3xl"></div>
      </div>

      <div class="relative z-10 max-w-2xl">
        <div v-if="$frontmatter.kicker" class="kicker mb-4 text-cyan-400 uppercase text-sm tracking-wider">
          {{ $frontmatter.kicker }}
        </div>
        <h1 class="text-4xl font-bold mb-6 text-white">
          <slot />
        </h1>
        <div v-if="$frontmatter.description" class="text-lg text-slate-300 leading-relaxed">
          {{ $frontmatter.description }}
        </div>
      </div>
    </div>
    
    <!-- Right side: Image -->
    <div 
      class="bg-cover bg-center relative" 
      :style="{ backgroundImage: `url(${$frontmatter.image || 'https://images.unsplash.com/photo-1582719471384-894fbb16e074?w=1200&q=80'})` }"
    >
      <div class="absolute inset-0 bg-gradient-to-l from-black/20 to-black/40"></div>
    </div>
  </div>
</template>

<style scoped>
.image-right-layout {
  font-family: var(--font-body);
}
</style>

