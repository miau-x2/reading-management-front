<script setup>
import SiteHeader from '../components/SiteHeader.vue'
import { dashboardData } from '../data/mockData'
</script>

<template>
  <div class="font-sans antialiased min-h-screen flex flex-col bg-background-light text-text-main">
    <SiteHeader authenticated />

    <div class="flex flex-1 justify-center pt-24 md:pt-32">
      <main class="flex-1 max-w-[1200px] py-12 px-6 md:px-12 lg:px-24 overflow-y-auto">
        <div class="w-full flex flex-col gap-16">
          <header class="flex flex-col gap-2">
            <p class="text-text-muted text-sm uppercase tracking-[0.1em] font-sans">{{ dashboardData.dateLabel }}</p>
            <h1 class="text-text-main text-4xl md:text-5xl font-display font-medium leading-tight tracking-tight">{{ dashboardData.greeting }}</h1>
          </header>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16">
            <section class="lg:col-span-7 flex flex-col gap-6">
              <h2 class="text-text-main text-lg font-display font-medium border-b border-surface-border pb-4">현재 읽고 있는 책</h2>
              <div class="flex flex-col sm:flex-row gap-8 items-start bg-white p-6 border border-surface-border rounded shadow-sm">
                <div class="w-32 sm:w-40 shrink-0">
                  <img :src="dashboardData.currentBook.image" alt="Book Cover" class="w-full h-auto aspect-[3/4] object-cover shadow-md rounded-sm border border-gray-100 grayscale hover:grayscale-0 transition duration-300" />
                </div>
                <div class="flex flex-col flex-1 h-full justify-between py-2 gap-6">
                  <div>
                    <p class="text-text-muted text-xs uppercase tracking-widest mb-2 font-sans">{{ dashboardData.currentBook.category }}</p>
                    <h3 class="text-text-main text-2xl font-display font-medium leading-snug mb-1">{{ dashboardData.currentBook.title }}</h3>
                    <p class="text-text-muted text-sm font-sans">{{ dashboardData.currentBook.author }}</p>
                  </div>
                  <div class="flex flex-col gap-3 w-full mt-auto">
                    <div class="flex justify-between items-center text-xs text-text-muted font-sans uppercase tracking-wide">
                      <span>진행률</span>
                      <span>{{ dashboardData.currentBook.progress }}%</span>
                    </div>
                    <div class="w-full h-[2px] bg-surface-border relative rounded-full overflow-hidden">
                      <div class="absolute top-0 left-0 h-full bg-[#11d41e]" :style="{ width: `${dashboardData.currentBook.progress}%` }"></div>
                    </div>
                    <a class="mt-4 w-full bg-transparent hover:bg-gray-50 text-text-main border border-surface-border py-3 px-4 text-sm font-sans tracking-wide transition-colors flex items-center justify-center gap-2 group rounded-sm" href="#/book">
                      <span class="material-symbols-outlined text-text-muted group-hover:text-[#11d41e] text-[18px]">edit</span>
                      노트 작성
                    </a>
                  </div>
                </div>
              </div>
            </section>

            <section class="lg:col-span-5 flex flex-col gap-6">
              <h2 class="text-text-main text-lg font-display font-medium border-b border-surface-border pb-4">독서 통계</h2>
              <div class="grid grid-cols-2 gap-6">
                <div
                  v-for="stat in dashboardData.stats"
                  :key="stat.label"
                  class="flex flex-col gap-2 p-6 bg-white border border-surface-border rounded shadow-sm"
                  :class="stat.wide ? 'col-span-2 relative overflow-hidden group' : ''"
                >
                  <div v-if="stat.wide" class="absolute inset-0 bg-[#1E3F20] opacity-0 group-hover:opacity-5 transition-opacity"></div>
                  <span class="text-text-main font-display font-medium" :class="stat.wide ? 'text-3xl' : 'text-4xl'">{{ stat.value }}</span>
                  <span class="text-text-muted text-xs font-sans uppercase tracking-widest">{{ stat.label }}</span>
                </div>
              </div>
            </section>
          </div>

          <section class="flex flex-col gap-6 w-full">
            <div class="flex justify-between items-end border-b border-surface-border pb-4">
              <h2 class="text-text-main text-lg font-display font-medium">최근 작성한 노트</h2>
              <a class="text-text-muted hover:text-[#11d41e] text-xs font-sans uppercase tracking-widest transition-colors flex items-center gap-1" href="#/book">
                모두 보기 <span class="material-symbols-outlined text-[14px]">arrow_forward</span>
              </a>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
              <article
                v-for="note in dashboardData.notes"
                :key="`${note.book}-${note.when}`"
                class="flex flex-col gap-4 pl-5 py-1"
                :class="note.quote ? 'border-l-2 border-[#11d41e]' : 'border-l-2 border-surface-border hover:border-[#11d41e] transition-colors'"
              >
                <blockquote v-if="note.quote" class="text-text-main font-display text-base italic leading-relaxed">{{ note.text }}</blockquote>
                <p v-else class="text-text-main font-display text-base leading-relaxed">{{ note.text }}</p>
                <div class="flex justify-between items-center text-xs text-text-muted font-sans">
                  <span class="font-medium text-text-main">{{ note.book }}</span>
                  <span>{{ note.when }}</span>
                </div>
              </article>
            </div>
          </section>
        </div>
      </main>
    </div>
  </div>
</template>
