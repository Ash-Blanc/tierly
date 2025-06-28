<template>
    <div class="overflow-x-hidden">
        <TierlyHeroSection />
        <ProblemSection />
        <SolutionSection />
        <EarlyAccessSection id="early-access" />
    </div>
</template>

<script setup>
import TierlyHeroSection from '~/components/landing/TierlyHeroSection.vue';
import ProblemSection from '~/components/landing/ProblemSection.vue';
import SolutionSection from '~/components/landing/SolutionSection.vue';
import EarlyAccessSection from '~/components/landing/EarlyAccessSection.vue';
// Nuxt's useHead composable for SEO
useHead({
    title: 'Tierly - AI-Powered Revenue & Pricing for SaaS Startups',
    meta: [
        { name: 'description', content: 'Stop guessing at pricing. Tierly uses AI to help early-stage SaaS startups design optimal pricing tiers, discover value metrics, and accelerate growth.' }
    ],
});
</script>