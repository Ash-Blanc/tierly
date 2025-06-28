<template>
  <header class="sticky top-0 z-50 bg-base-200/80 backdrop-blur-md shadow-sm">
    <div class="container mx-auto px-4">
      <div class="navbar py-3">
        <div class="navbar-start">
          <NuxtLink to="/" class="btn btn-ghost px-2 normal-case text-xl">
            <AppLogo />
          </NuxtLink>
        </div>
        <div class="navbar-end">
          <!-- ThemeToggle can be a separate component -->
          <a href="#early-access" class="btn btn-sm sm:btn-md btn-primary ml-3 hover:shadow-md transition-shadow">
            Get Early Access
          </a>
        </div>
      </div>
    </div>
  </header>
</template>

<script setup>
import AppLogo from '~/components/AppLogo.vue';
// Import ThemeToggle if you extracted it
</script>