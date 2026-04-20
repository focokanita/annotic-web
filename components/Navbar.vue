<script setup lang="ts">
import { onMounted, ref } from "vue";
import { useTheme } from "@/composables/useTheme";

const { toggleTheme } = useTheme();
const {
  app: { baseURL },
} = useRuntimeConfig();

const publicBase = baseURL.endsWith("/") ? baseURL : `${baseURL}/`;
const publicSrc = (path: string) => `${publicBase}${path}`;

const logoSrc = publicSrc("logo.png");
const nameColorSrc = publicSrc("images/name-color.png");
const mobileMenuOpen = ref(false);

const isDark = ref(
  import.meta.client
    ? document.documentElement.classList.contains("dark")
    : false,
);

const syncThemeIcon = () => {
  isDark.value = document.documentElement.classList.contains("dark");
};

const handleToggle = () => {
  toggleTheme();
  syncThemeIcon();
};

const toggleMobileMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value;
};

const closeMobileMenu = () => {
  mobileMenuOpen.value = false;
};

onMounted(() => {
  syncThemeIcon();
});
</script>

<template>
  <nav
    class="sticky top-0 z-50 border-b border-slate-200 dark:border-[#1F2937] bg-white dark:bg-[#111827] backdrop-blur-xl transition-colors duration-200"
  >
    <div
      class="relative max-w-7xl mx-auto h-[70px] px-4 sm:px-6 flex items-center justify-between"
    >
      <div class="flex items-center gap-[0.0rem] -ml-2 sm:-ml-16 shrink-0">
        <img :src="logoSrc" alt="Annotic logo" class="h-10 sm:h-12 w-auto" />

        <img
          :src="nameColorSrc"
          alt="Annotic"
          class="h-9 sm:h-11 w-auto -ml-4 sm:-ml-6"
        />
      </div>

      <div
        class="hidden md:flex items-center gap-8 text-sm absolute left-1/2 top-1/2 -translate-x-1/2 -translate-y-1/2"
      >
        <a
          href="#features"
          class="text-slate-600 dark:text-[#9CA3AF] hover:text-[#22D3EE] transition-colors duration-200"
          >Features</a
        >
        <a
          href="#how-it-works"
          class="text-slate-600 dark:text-[#9CA3AF] hover:text-[#22D3EE] transition-colors duration-200"
          >How It Works</a
        >
        <a
          href="#use-cases"
          class="text-slate-600 dark:text-[#9CA3AF] hover:text-[#22D3EE] transition-colors duration-200"
          >Use Cases</a
        >
        <a
          href="#why-annotic"
          class="text-slate-600 dark:text-[#9CA3AF] hover:text-[#22D3EE] transition-colors duration-200"
          >Why Annotic</a
        >
      </div>

      <div class="hidden md:flex items-center gap-3 -mr-16">
        <!-- Theme Toggle Button -->
        <button
          @click="handleToggle"
          :aria-label="isDark ? 'Switch to light mode' : 'Switch to dark mode'"
          class="h-9 w-9 rounded-lg border-0 ring-0 outline-none shadow-none focus:outline-none focus:ring-0 appearance-none grid place-items-center text-slate-600 dark:text-[#9CA3AF] hover:bg-slate-200 dark:hover:bg-[#1F2937] hover:text-[#22D3EE] transition"
        >
          <!-- Sun Icon (shown in dark mode) -->
          <svg
            v-if="isDark"
            class="w-5 h-5"
            fill="none"
            stroke="currentColor"
            stroke-linecap="round"
            stroke-linejoin="round"
            stroke-width="1.8"
            viewBox="0 0 24 24"
          >
            <circle cx="12" cy="12" r="5" />
            <line x1="12" y1="1" x2="12" y2="3" />
            <line x1="12" y1="21" x2="12" y2="23" />
            <line x1="4.22" y1="4.22" x2="5.64" y2="5.64" />
            <line x1="18.36" y1="18.36" x2="19.78" y2="19.78" />
            <line x1="1" y1="12" x2="3" y2="12" />
            <line x1="21" y1="12" x2="23" y2="12" />
            <line x1="4.22" y1="19.78" x2="5.64" y2="18.36" />
            <line x1="18.36" y1="5.64" x2="19.78" y2="4.22" />
          </svg>

          <!-- Moon Icon (shown in light mode) -->
          <svg
            v-else
            class="w-5 h-5"
            fill="none"
            stroke="currentColor"
            stroke-linecap="round"
            stroke-linejoin="round"
            stroke-width="1.8"
            viewBox="0 0 24 24"
          >
            <path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79Z" />
          </svg>
        </button>

        <button
          class="px-5 py-2 rounded-xl bg-transparent text-sm font-semibold text-slate-900 dark:text-[#E5E7EB] hover:bg-[rgba(139,92,246,0.10)] transition-colors duration-200"
        >
          Try Demo
        </button>
        <button
          class="px-5 py-2 rounded-xl text-sm font-semibold text-white bg-[#1E3A8A] hover:bg-[#2563EB] transition-colors duration-200"
        >
          Download
        </button>
      </div>

      <div class="md:hidden flex items-center gap-2">
        <button
          @click="handleToggle"
          :aria-label="isDark ? 'Switch to light mode' : 'Switch to dark mode'"
          class="h-10 w-10 rounded-lg border border-slate-200 dark:border-[#1F2937] grid place-items-center text-slate-600 dark:text-[#9CA3AF] hover:bg-slate-200 dark:hover:bg-[#1F2937] hover:text-[#22D3EE] transition"
        >
          <svg
            v-if="isDark"
            class="w-5 h-5"
            fill="none"
            stroke="currentColor"
            stroke-linecap="round"
            stroke-linejoin="round"
            stroke-width="1.8"
            viewBox="0 0 24 24"
          >
            <circle cx="12" cy="12" r="5" />
            <line x1="12" y1="1" x2="12" y2="3" />
            <line x1="12" y1="21" x2="12" y2="23" />
            <line x1="4.22" y1="4.22" x2="5.64" y2="5.64" />
            <line x1="18.36" y1="18.36" x2="19.78" y2="19.78" />
            <line x1="1" y1="12" x2="3" y2="12" />
            <line x1="21" y1="12" x2="23" y2="12" />
            <line x1="4.22" y1="19.78" x2="5.64" y2="18.36" />
            <line x1="18.36" y1="5.64" x2="19.78" y2="4.22" />
          </svg>
          <svg
            v-else
            class="w-5 h-5"
            fill="none"
            stroke="currentColor"
            stroke-linecap="round"
            stroke-linejoin="round"
            stroke-width="1.8"
            viewBox="0 0 24 24"
          >
            <path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79Z" />
          </svg>
        </button>

        <button
          @click="toggleMobileMenu"
          aria-label="Toggle navigation menu"
          class="h-10 w-10 rounded-lg border border-slate-200 dark:border-[#1F2937] grid place-items-center text-slate-700 dark:text-[#E5E7EB] hover:bg-slate-200 dark:hover:bg-[#1F2937] transition"
        >
          <svg
            v-if="!mobileMenuOpen"
            class="w-5 h-5"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            viewBox="0 0 24 24"
          >
            <path d="M4 6h16" />
            <path d="M4 12h16" />
            <path d="M4 18h16" />
          </svg>
          <svg
            v-else
            class="w-5 h-5"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            viewBox="0 0 24 24"
          >
            <path d="M6 6l12 12" />
            <path d="M18 6L6 18" />
          </svg>
        </button>
      </div>
    </div>

    <div
      v-if="mobileMenuOpen"
      class="md:hidden border-t border-slate-200 dark:border-[#1F2937] bg-white dark:bg-[#111827] px-4 py-4"
    >
      <div class="flex flex-col gap-2 text-[15px]">
        <a
          href="#features"
          @click="closeMobileMenu"
          class="px-3 py-2 rounded-lg text-slate-700 dark:text-[#E5E7EB] hover:bg-slate-100 dark:hover:bg-[#1F2937]"
          >Features</a
        >
        <a
          href="#how-it-works"
          @click="closeMobileMenu"
          class="px-3 py-2 rounded-lg text-slate-700 dark:text-[#E5E7EB] hover:bg-slate-100 dark:hover:bg-[#1F2937]"
          >How It Works</a
        >
        <a
          href="#use-cases"
          @click="closeMobileMenu"
          class="px-3 py-2 rounded-lg text-slate-700 dark:text-[#E5E7EB] hover:bg-slate-100 dark:hover:bg-[#1F2937]"
          >Use Cases</a
        >
        <a
          href="#why-annotic"
          @click="closeMobileMenu"
          class="px-3 py-2 rounded-lg text-slate-700 dark:text-[#E5E7EB] hover:bg-slate-100 dark:hover:bg-[#1F2937]"
          >Why Annotic</a
        >
      </div>

      <div class="mt-4 grid grid-cols-1 gap-3">
        <button
          @click="closeMobileMenu"
          class="min-h-11 w-full rounded-xl bg-transparent text-base font-semibold text-slate-900 dark:text-[#E5E7EB] hover:bg-[rgba(139,92,246,0.10)] transition-colors duration-200"
        >
          Try Demo
        </button>
        <button
          @click="closeMobileMenu"
          class="min-h-11 w-full rounded-xl text-base font-semibold text-white bg-[#1E3A8A] hover:bg-[#2563EB] transition-colors duration-200"
        >
          Download
        </button>
      </div>
    </div>
  </nav>
</template>
