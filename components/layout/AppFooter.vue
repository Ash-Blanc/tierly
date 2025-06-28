<template>
  <footer class="bg-base-300 py-8">
    <div class="container mx-auto px-4 text-center text-base-content/70">
      <div class="mb-3">
        <AppLogo class="opacity-80"/>
      </div>
      <p class="text-xs">
        © {{ new Date().getFullYear() }} Tierly. All Rights Reserved.
      </p>
      <p class="text-xs mt-1 opacity-80">
        Intelligent Revenue for Ambitious Startups.
      </p>
      <div class="mt-3 space-x-4 text-xs">
        <NuxtLink to="/privacy-policy" class="link link-hover">Privacy Policy</NuxtLink>
        <NuxtLink to="/terms-of-service" class="link link-hover">Terms of Service</NuxtLink>
      </div>
    </div>
  </footer>
</template>
<script setup>
import AppLogo from '~/components/AppLogo.vue';
</script>