<template>
  <div class="overflow-x-hidden font-outfit">
    <NuxtLayout>
      <NuxtPage />
    </NuxtLayout>
  </div>
</template>

<script setup lang="ts">
useHead({
  htmlAttrs: {
    'data-theme': 'emerald'
  }
})
</script>
