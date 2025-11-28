<template>
  <SlideContainer variant="subtle">
    <div class="flex-1 flex flex-col justify-center items-center px-16 py-12">
      <div class="max-w-4xl w-full text-center">
        <h1 class="text-5xl font-bold mb-12 bg-gradient-to-r from-white to-slate-300 bg-clip-text text-transparent" style="font-family: var(--font-display)">
          Agenda
        </h1>
        <ol class="leading-relaxed space-y-4 agenda-list inline-block text-left">
          <li v-for="(item, index) in afterAgendaItems" :key="'after-' + index">
            {{ item }}
          </li>
        </ol>
      </div>
    </div>
  </SlideContainer>
</template>

<script setup lang="ts">
import SlideContainer from './shared/SlideContainer.vue'

const afterAgendaItems = [
  'AI Adoption POV: Where AI Creates Value',
  'Platform & Technical Capabilities: Building for Scale & Reliability',
  'AI Execution Strategy: How We Deliver Value',
  'Talent & Organization: Building A New Capability'
]
</script>

<style scoped>
.agenda-list {
  color: var(--clr-text-secondary);
  counter-reset: item;
  list-style: none;
  font-size: 0.75rem;
}

.agenda-list li {
  counter-increment: item;
  position: relative;
  padding-left: 2.5rem;
}

.agenda-list li::before {
  content: counter(item);
  position: absolute;
  left: 0;
  top: 0;
  color: var(--clr-accent);
  font-weight: 700;
  font-size: 0.75rem;
}
</style>

