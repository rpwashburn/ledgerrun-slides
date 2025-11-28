<template>
  <div class="slidev-layout split-image-title h-full w-full grid grid-cols-2 gap-0">
    <!-- Left side: Image -->
    <div 
      class="bg-cover bg-center relative" 
      :style="{ backgroundImage: `url(${$frontmatter.background || 'https://images.unsplash.com/photo-1582719471384-894fbb16e074?w=1200&q=80'})` }"
    >
      <div class="absolute inset-0 bg-gradient-to-br from-black/20 to-black/40"></div>
    </div>
    
    <!-- Right side: Content -->
    <div class="flex flex-col justify-center px-16" style="background: var(--clr-bg);">
      <div class="max-w-2xl">
        <div v-if="$frontmatter.kicker" class="kicker mb-4">
          {{ $frontmatter.kicker }}
        </div>
        <h1 class="title text-white mb-6">
          <slot />
        </h1>
        <div v-if="$frontmatter.subtitle" class="subtitle">
          {{ $frontmatter.subtitle }}
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'
</script>

