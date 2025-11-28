<template>
  <div class="absolute inset-0 grid grid-cols-2 gap-0">
    <!-- Left side: Image -->
    <div 
      class="bg-cover bg-center relative" 
      :style="{ backgroundImage: `url(${backgroundImage})` }"
    >
      <div class="absolute inset-0 bg-gradient-to-br from-black/20 to-black/40"></div>
    </div>
    
    <!-- Right side: Content -->
    <div class="flex flex-col justify-center px-16 bg-gradient-to-bl from-slate-900 via-slate-800 to-slate-900 relative overflow-hidden">
      <!-- Subtle background pattern -->
      <div class="absolute inset-0 opacity-5">
        <div class="absolute top-0 right-0 w-96 h-96 bg-blue-500 rounded-full blur-3xl"></div>
      </div>

      <div class="relative z-10 max-w-2xl">
        <h1 class="text-5xl font-bold text-white mb-6 leading-tight">
          Embracing AI to Elevate Clinical Trials
        </h1>
        <p class="text-xl text-slate-300 leading-relaxed">
          LedgerRun's strategic approach to leveraging AI
        </p>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
const backgroundImage = 'https://images.unsplash.com/photo-1582719471384-894fbb16e074?w=1200&q=80'
</script>

<style scoped>
h1 {
  font-family: var(--font-display);
  letter-spacing: -0.02em;
}
</style>

