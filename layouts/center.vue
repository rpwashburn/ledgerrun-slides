<template>
  <div class="slidev-layout center-layout h-full w-full relative overflow-hidden">
    <!-- Gradient background -->
    <div class="absolute inset-0 bg-gradient-to-br from-slate-900 via-slate-800 to-slate-900"></div>
    
    <!-- Subtle background pattern -->
    <div class="absolute inset-0 opacity-5">
      <div class="absolute top-0 right-0 w-96 h-96 bg-blue-500 rounded-full blur-3xl"></div>
      <div class="absolute bottom-0 left-0 w-96 h-96 bg-emerald-500 rounded-full blur-3xl"></div>
    </div>

    <!-- Content -->
    <div class="relative z-10 h-full flex flex-col justify-center items-center px-16 py-12">
      <div class="max-w-4xl w-full text-center">
        <slot />
      </div>
    </div>
  </div>
</template>

<style scoped>
.center-layout {
  color: var(--clr-text-primary);
  font-family: var(--font-body);
}

.center-layout h1 {
  font-family: var(--font-display);
  font-size: var(--fs-xl);
  font-weight: 700;
  margin-bottom: 3rem;
  background: linear-gradient(to right, #ffffff, #cbd5e1);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}

.center-layout ol, .center-layout ul {
  text-align: left;
  display: inline-block;
  max-width: 600px;
}
</style>

