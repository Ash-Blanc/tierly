<template>
  <section class="relative min-h-[85vh] sm:min-h-[90vh] flex items-center text-center overflow-hidden px-4">
    <div class="absolute inset-0 -z-10 bg-gradient-to-br from-base-300 via-base-100 to-base-300">
      <div 
        class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-[120%] h-[120%] opacity-25 animate-subtle-rotate"
        style="background-image: radial-gradient(ellipse at center, oklch(var(--p)/.5) 0%, oklch(var(--s)/.3) 45%, transparent 70%); filter: blur(60px);"
      ></div>
    </div>

    <div class="relative z-10 animate-fade-in-slow max-w-4xl mx-auto">
      <h1 
        class="text-5xl sm:text-6xl md:text-7xl font-extrabold text-base-content mb-5 !leading-tight tracking-tight"
      >
        Stop Guessing. <span class="text-primary">Start Growing.</span>
      </h1>
      <p class="text-lg sm:text-xl md:text-2xl text-base-content/75 max-w-3xl mx-auto mb-10 font-light">
        Introducing Tierly, the AI-first revenue platform that crafts your perfect pricing strategy, so you can focus on building your product.
      </p>
       <a href="#early-access" 
         class="btn btn-primary btn-lg animate-subtle-pulse shadow-md hover:shadow-lg transform hover:scale-105 transition-all duration-300 px-8">
        Find Your Optimal Price
      </a>
    </div>
  </section>
</template>
<script setup>
// Animations defined in Tailwind config
</script>