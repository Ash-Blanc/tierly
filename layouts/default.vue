<template>
  <div class="flex flex-col min-h-screen bg-base-100 text-base-content antialiased">
    <AppHeader />
    <main class="flex-grow">
      <slot /> <!-- This is where the page content (e.g., from pages/index.vue) will be injected -->
    </main>
    <AppFooter />
  </div>
</template>

<script setup>
import AppHeader from '~/components/layout/AppHeader.vue';
import AppFooter from '~/components/layout/AppFooter.vue';
</script>