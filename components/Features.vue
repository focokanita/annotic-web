<script setup lang="ts">
import {
  AlertTriangle,
  Brain,
  Clock,
  FileCheck,
  LayoutDashboard,
  Microscope,
  Sparkles,
  Target,
  XCircle,
  Zap,
} from "lucide-vue-next";
</script>

<template>
  <div class="bg-white dark:bg-[#0B0B12] transition-colors duration-200">
    <section
      class="py-16 sm:py-24 px-4 sm:px-6 [font-family:Inter,ui-sans-serif,system-ui,sans-serif]"
    >
      <div class="max-w-6xl mx-auto">
        <div class="text-center mb-14">
          <h2
            class="text-3xl sm:text-4xl lg:text-5xl font-extrabold tracking-tight text-slate-900 dark:text-[#E5E7EB] transition-colors duration-200"
          >
            The Problem with
            <span
              class="bg-gradient-to-r from-[#8B5CF6] via-[#5B21B6] to-[#22D3EE] bg-clip-text text-transparent"
              >Traditional Annotation</span
            >
          </h2>
          <p
            class="mt-5 text-base text-slate-600 dark:text-[#9CA3AF] leading-7 transition-colors duration-200"
          >
            See how Annotic transforms the annotation workflow.
          </p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-5 sm:gap-8">
          <article
            class="rounded-2xl border border-slate-200 dark:border-[#1F2937] bg-slate-100 dark:bg-[#111827] p-6 sm:p-8 shadow-sm transition-all duration-300 hover:-translate-y-1 hover:border-[#8B5CF6] hover:shadow-[0_16px_38px_rgba(139,92,246,0.22)]"
          >
            <div class="flex items-center gap-3 mb-7">
              <span
                class="w-12 h-12 rounded-xl bg-[rgba(139,92,246,0.12)] grid place-items-center shrink-0"
              >
                <Zap class="w-6 h-6 text-[#8B5CF6]" stroke-width="1.9" />
              </span>
              <h3
                class="text-2xl font-semibold text-slate-900 dark:text-[#E5E7EB] transition-colors duration-200"
              >
                With Annotic
              </h3>
            </div>

            <ul class="space-y-6">
              <li
                class="flex items-center gap-4 text-base leading-7 text-slate-600 dark:text-[#9CA3AF]"
              >
                <span
                  class="w-12 h-12 rounded-xl bg-[rgba(139,92,246,0.12)] grid place-items-center shrink-0"
                >
                  <Brain class="w-6 h-6 text-[#8B5CF6]" stroke-width="1.9" />
                </span>
                <span>AI detects and suggests annotations automatically</span>
              </li>
              <li
                class="flex items-center gap-4 text-base leading-7 text-slate-600 dark:text-[#9CA3AF]"
              >
                <span
                  class="w-12 h-12 rounded-xl bg-[rgba(139,92,246,0.12)] grid place-items-center shrink-0"
                >
                  <Target class="w-6 h-6 text-[#8B5CF6]" stroke-width="1.9" />
                </span>
                <span>Smart labeling with confidence scores</span>
              </li>
              <li
                class="flex items-center gap-4 text-base leading-7 text-slate-600 dark:text-[#9CA3AF]"
              >
                <span
                  class="w-12 h-12 rounded-xl bg-[rgba(139,92,246,0.12)] grid place-items-center shrink-0"
                >
                  <Sparkles class="w-6 h-6 text-[#8B5CF6]" stroke-width="1.9" />
                </span>
                <span>Batch approve to save hours of work</span>
              </li>
            </ul>
          </article>

          <article
            class="rounded-2xl border border-slate-200 dark:border-[#1F2937] bg-slate-100 dark:bg-[#111827] p-6 sm:p-8 shadow-sm transition-all duration-300 hover:-translate-y-1 hover:border-[#F87171] hover:shadow-[0_16px_38px_rgba(248,113,113,0.22)]"
          >
            <div class="flex items-center gap-3 mb-7">
              <span
                class="w-12 h-12 rounded-xl bg-[rgba(248,113,113,0.12)] grid place-items-center shrink-0"
              >
                <XCircle class="w-6 h-6 text-[#F87171]" stroke-width="1.9" />
              </span>
              <h3
                class="text-xl font-semibold text-slate-900 dark:text-[#E5E7EB] transition-colors duration-200"
              >
                Without Annotic
              </h3>
            </div>

            <ul class="space-y-6">
              <li
                class="flex items-center gap-4 text-base leading-7 text-slate-600 dark:text-[#9CA3AF]"
              >
                <span
                  class="w-12 h-12 rounded-xl bg-[rgba(248,113,113,0.12)] grid place-items-center shrink-0"
                >
                  <Clock class="w-6 h-6 text-[#F87171]" stroke-width="1.9" />
                </span>
                <span>Manual annotation is painfully slow</span>
              </li>
              <li
                class="flex items-center gap-4 text-base leading-7 text-slate-600 dark:text-[#9CA3AF]"
              >
                <span
                  class="w-12 h-12 rounded-xl bg-[rgba(248,113,113,0.12)] grid place-items-center shrink-0"
                >
                  <AlertTriangle
                    class="w-6 h-6 text-[#F87171]"
                    stroke-width="1.9"
                  />
                </span>
                <span>Repetitive tasks drain productivity</span>
              </li>
              <li
                class="flex items-center gap-4 text-base leading-7 text-slate-600 dark:text-[#9CA3AF]"
              >
                <span
                  class="w-12 h-12 rounded-xl bg-[rgba(248,113,113,0.12)] grid place-items-center shrink-0"
                >
                  <XCircle class="w-6 h-6 text-[#F87171]" stroke-width="1.9" />
                </span>
                <span>Human errors reduce dataset quality</span>
              </li>
            </ul>
          </article>
        </div>
      </div>
    </section>

    <section
      id="features"
      class="py-16 sm:py-24 px-4 sm:px-6 bg-white dark:bg-[#0B0B12] text-slate-900 dark:text-[#E5E7EB] transition-colors duration-200"
    >
      <div class="max-w-7xl mx-auto">
        <div class="text-center mb-14 max-w-3xl mx-auto">
          <h2
            class="text-3xl sm:text-4xl lg:text-5xl font-semibold tracking-tight text-slate-900 dark:text-[#E5E7EB] transition-colors duration-200"
          >
            Powerful
            <span
              class="bg-gradient-to-r from-[#8B5CF6] to-[#22D3EE] bg-clip-text text-transparent"
              >Features</span
            >
          </h2>
          <p
            class="mt-4 text-base sm:text-lg text-slate-600 dark:text-[#9CA3AF] font-normal transition-colors duration-200"
          >
            Everything you need to build high-quality datasets, faster.
          </p>
        </div>

        <div class="grid gap-6 grid-cols-1 lg:grid-cols-2 xl:grid-cols-4">
          <article
            class="bg-slate-100 dark:bg-[#111827] border border-slate-200 dark:border-[#1F2937] rounded-xl p-6 transition-all duration-300 hover:border-[#8B5CF6] hover:shadow-[0_20px_50px_rgba(139,92,246,0.20)] hover:-translate-y-1"
          >
            <div
              class="w-12 h-12 flex items-center justify-center rounded-lg bg-[rgba(30,58,138,0.22)] text-[#22D3EE] mb-4"
            >
              <Brain class="w-6 h-6 text-[#8B5CF6]" stroke-width="1.9" />
            </div>
            <h3
              class="mt-5 text-slate-900 dark:text-[#E5E7EB] font-semibold transition-colors duration-200"
            >
              AI-Assisted Annotation
            </h3>
            <p
              class="mt-3 text-slate-600 dark:text-[#9CA3AF] text-sm transition-colors duration-200"
            >
              Detect similar objects, suggest labels, and batch approve
              annotations.
            </p>
          </article>
          <article
            class="bg-slate-100 dark:bg-[#111827] border border-slate-200 dark:border-[#1F2937] rounded-xl p-6 transition-all duration-300 hover:border-[#8B5CF6] hover:shadow-[0_20px_50px_rgba(139,92,246,0.20)] hover:-translate-y-1"
          >
            <div
              class="w-12 h-12 flex items-center justify-center rounded-lg bg-[rgba(30,58,138,0.22)] text-[#22D3EE] mb-4"
            >
              <LayoutDashboard
                class="w-6 h-6 text-[#8B5CF6]"
                stroke-width="1.9"
              />
            </div>
            <h3
              class="mt-5 text-slate-900 dark:text-[#E5E7EB] font-semibold transition-colors duration-200"
            >
              Smart Workflow
            </h3>
            <p
              class="mt-3 text-slate-600 dark:text-[#9CA3AF] text-sm transition-colors duration-200"
            >
              Single-window interface with fast navigation and shortcuts.
            </p>
          </article>
          <article
            class="bg-slate-100 dark:bg-[#111827] border border-slate-200 dark:border-[#1F2937] rounded-xl p-6 transition-all duration-300 hover:border-[#8B5CF6] hover:shadow-[0_20px_50px_rgba(139,92,246,0.20)] hover:-translate-y-1"
          >
            <div
              class="w-12 h-12 flex items-center justify-center rounded-lg bg-[rgba(30,58,138,0.22)] text-[#22D3EE] mb-4"
            >
              <FileCheck class="w-6 h-6 text-[#8B5CF6]" stroke-width="1.9" />
            </div>
            <h3
              class="mt-5 text-slate-900 dark:text-[#E5E7EB] font-semibold transition-colors duration-200"
            >
              Dataset Ready
            </h3>
            <p
              class="mt-3 text-slate-600 dark:text-[#9CA3AF] text-sm transition-colors duration-200"
            >
              Export in YOLO, JSON, or Pascal VOC formats instantly.
            </p>
          </article>
          <article
            class="bg-slate-100 dark:bg-[#111827] border border-slate-200 dark:border-[#1F2937] rounded-xl p-6 transition-all duration-300 hover:border-[#8B5CF6] hover:shadow-[0_20px_50px_rgba(139,92,246,0.20)] hover:-translate-y-1"
          >
            <div
              class="w-12 h-12 flex items-center justify-center rounded-lg bg-[rgba(30,58,138,0.22)] text-[#22D3EE] mb-4"
            >
              <Microscope class="w-6 h-6 text-[#8B5CF6]" stroke-width="1.9" />
            </div>
            <h3
              class="mt-5 text-slate-900 dark:text-[#E5E7EB] font-semibold transition-colors duration-200"
            >
              AI Post-Processing
            </h3>
            <p
              class="mt-3 text-slate-600 dark:text-[#9CA3AF] text-sm transition-colors duration-200"
            >
              Cleanup, patch extraction, and duplicate detection.
            </p>
          </article>
        </div>
      </div>
    </section>
  </div>
</template>
