<script setup lang="ts">
import { useTheme } from "./composables/useTheme";
import Navbar from "./components/Navbar.vue";
import Hero from "./components/Hero.vue";
import Features from "./components/Features.vue";
import HowItWorks from "./components/HowItWorks.vue";
import Footer from "./components/Footer.vue";

const { initTheme } = useTheme();

if (import.meta.client) {
  initTheme();
}
</script>

<template>
  <div
    class="min-h-screen bg-white dark:bg-[#0B0B12] text-slate-900 dark:text-[#E5E7EB] transition-colors duration-200"
  >
    <div
      class="pointer-events-none fixed inset-0 -z-10 bg-[radial-gradient(circle_at_15%_10%,rgba(139,92,246,0.16),transparent_35%),radial-gradient(circle_at_85%_30%,rgba(34,211,238,0.12),transparent_40%)]"
    ></div>
    <Navbar />
    <Hero />
    <Features />
    <HowItWorks />
    <Footer />
  </div>
</template>
