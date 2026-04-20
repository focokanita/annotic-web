<script setup lang="ts">
import PreviewDemo from "./PreviewDemo.vue";
</script>

<template>
  <section
    class="relative px-4 sm:px-6 pt-10 sm:pt-12 pb-14 sm:pb-16 overflow-hidden bg-white dark:bg-[#0B0B12] transition-colors duration-200"
  >
    <div
      class="pointer-events-none absolute inset-0 bg-[radial-gradient(circle_at_18%_16%,rgba(139,92,246,0.24),transparent_44%),radial-gradient(circle_at_82%_28%,rgba(34,211,238,0.14),transparent_44%)]"
    ></div>

    <div class="relative max-w-7xl mx-auto text-center">
      <div
        class="inline-flex items-center gap-2 mb-7 px-4 py-1.5 rounded-full border border-slate-200 dark:border-[#1F2937] bg-slate-100 dark:bg-[#111827] backdrop-blur transition-colors duration-200"
      >
        <span class="w-2 h-2 rounded-full bg-[#22D3EE]"></span>
        <span
          class="text-sm text-slate-600 dark:text-[#9CA3AF] transition-colors duration-200"
          >AI-Powered Annotation Platform</span
        >
      </div>

      <h1
        class="mx-auto max-w-5xl text-[34px] sm:text-[46px] md:text-[68px] lg:text-[86px] font-extrabold leading-[0.98] sm:leading-[0.95] tracking-[-0.03em]"
      >
        <span
          class="text-slate-900 dark:text-[#E5E7EB] transition-colors duration-200"
          >AI-Powered Image Annotation.</span
        >
        <br />
        <span
          class="bg-gradient-to-r from-[#8B5CF6] via-[#5B21B6] to-[#22D3EE] bg-clip-text text-transparent drop-shadow-[0_0_24px_rgba(139,92,246,0.35)]"
        >
          Faster Than Ever.
        </span>
      </h1>

      <p
        class="mx-auto mt-6 sm:mt-8 max-w-3xl text-slate-600 dark:text-[#9CA3AF] text-base sm:text-lg md:text-2xl leading-[1.45] transition-colors duration-200"
      >
        Automate labeling, reduce manual work, and build high-quality datasets
        <br class="hidden lg:block" />
        with intelligent assistance.
      </p>

      <div
        class="mt-8 sm:mt-10 flex flex-col sm:flex-row gap-3 sm:gap-4 justify-center items-stretch sm:items-center"
      >
        <button
          class="inline-flex items-center justify-center gap-2 w-full sm:w-auto min-h-11 px-7 sm:px-9 py-3 rounded-2xl text-base font-semibold text-white bg-[#5B21B6] hover:bg-[#6D28D9] transition-colors duration-200"
        >
          <span class="text-xs">▶</span>
          <span>Try Demo</span>
        </button>
        <button
          class="inline-flex items-center justify-center gap-2 w-full sm:w-auto min-h-11 px-7 sm:px-9 py-3 rounded-2xl text-base font-semibold text-white bg-[#1E3A8A] hover:bg-[#2563EB] transition-colors duration-200"
        >
          <span>Download App</span>
          <span>→</span>
        </button>
      </div>

      <div class="mt-10 sm:mt-12">
        <PreviewDemo />
      </div>
    </div>
  </section>
</template>
