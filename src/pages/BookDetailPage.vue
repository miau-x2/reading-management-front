<script setup>
import { ref } from 'vue'
import { detailData } from '../data/mockData'

const progressEditing = ref(false)
const currentPage = ref(detailData.book.currentPage)
</script>

<template>
  <div class="bg-background min-h-screen text-text-main font-sans antialiased overflow-x-hidden selection:bg-accent selection:text-primary-fixed-dim">
    <div class="max-w-[1440px] mx-auto min-h-screen flex flex-col md:flex-row">
      <aside class="w-full md:w-[35%] lg:w-1/3 bg-background md:border-r border-border-color md:h-screen md:overflow-y-auto flex flex-col p-8 lg:p-12">
        <a class="flex items-center text-muted hover:text-[#1E3F20] transition-colors mb-8 md:mb-12 self-start group" href="#/dashboard">
          <span class="material-symbols-outlined mr-2 text-xl group-hover:-translate-x-1 transition-transform">arrow_back</span>
          <span class="text-sm font-medium tracking-wide">내 서재</span>
        </a>

        <div class="flex flex-col items-center md:items-start w-full">
          <div class="w-full max-w-[280px] md:max-w-full aspect-[2/3] bg-surface mb-8 border border-border-color relative group cursor-pointer shadow-sm bg-cover bg-center" :style="{ backgroundImage: `url('${detailData.book.image}')` }"></div>
          <h1 class="font-bold text-3xl lg:text-4xl leading-tight mb-3 text-text-main font-display text-center md:text-left">{{ detailData.book.title }}</h1>
          <p class="font-sans text-muted text-sm tracking-wide mb-8 uppercase text-center md:text-left">{{ detailData.book.authorMeta }}</p>

          <div class="w-full mb-8">
            <div class="flex justify-between items-end mb-2">
              <span class="font-sans text-[10px] text-muted uppercase tracking-wider">독서 진행률</span>
              <span class="font-display text-sm text-text-main">{{ detailData.book.progress }}%</span>
            </div>
            <div class="w-full h-[1px] bg-border-color mb-6">
              <div class="h-full bg-[#1E3F20] transition-all duration-500 ease-out" :style="{ width: `${detailData.book.progress}%` }"></div>
            </div>

            <div class="pt-6 border-t border-border-color">
              <div v-if="!progressEditing" class="flex items-center justify-between group">
                <div class="flex items-baseline gap-1">
                  <span class="font-sans text-[10px] uppercase tracking-widest text-muted mr-2">Current Page</span>
                  <span class="font-display text-sm text-text-main">{{ currentPage }}</span>
                  <span class="font-display text-sm text-muted">/ {{ detailData.book.totalPages }}</span>
                </div>
                <button class="w-8 h-8 flex items-center justify-center rounded-full hover:bg-accent/20 text-muted hover:text-[#1E3F20] transition-all" type="button" @click="progressEditing = true">
                  <span class="material-symbols-outlined text-xl">add</span>
                </button>
              </div>

              <div v-else class="mt-6 space-y-4">
                <div class="flex items-center gap-3">
                  <label class="font-display text-sm text-text-main whitespace-nowrap" for="current-page">현재 페이지</label>
                  <div class="flex items-baseline gap-2">
                    <input id="current-page" v-model="currentPage" class="w-16 bg-transparent border-0 border-b border-border-color p-0 font-display text-lg text-text-main focus:ring-0 focus:border-[#1E3F20] text-center" min="0" type="number" />
                    <span class="font-display text-sm text-muted">/ {{ detailData.book.totalPages }}</span>
                  </div>
                </div>
                <button class="w-full bg-[#1E3F20] text-surface font-sans font-medium text-xs py-3 hover:bg-text-main transition-colors uppercase tracking-widest" style="border-radius: 0px;" type="button" @click="progressEditing = false">
                  진도 저장
                </button>
              </div>
            </div>
          </div>
        </div>
      </aside>

      <main class="w-full md:flex-1 bg-surface md:h-screen flex flex-col relative">
        <div class="flex-1 overflow-y-auto p-6 md:p-12 lg:px-24 lg:py-16 scroll-smooth">
          <div class="max-w-[700px] mx-auto pb-32">
            <h2 class="font-sans text-xs text-muted uppercase tracking-widest mb-12 border-b border-border-color pb-4">Reading Notes</h2>
            <article v-for="note in detailData.notes" :key="note.date" class="mb-16 group relative">
              <div class="absolute -left-12 top-0 opacity-0 group-hover:opacity-100 transition-opacity hidden lg:block">
                <button class="text-muted hover:text-primary"><span class="material-symbols-outlined text-[18px]">more_horiz</span></button>
              </div>
              <div class="font-sans text-xs text-muted mb-4 tracking-wider">{{ note.date }}</div>
              <div class="prose-custom">
                <blockquote v-if="note.quote">{{ note.quote }}</blockquote>
                <p v-if="note.body" :class="note.quote ? 'mt-4 text-muted' : ''">{{ note.body }}</p>
              </div>
            </article>
          </div>
        </div>

        <div class="sticky md:absolute bottom-0 left-0 w-full bg-surface/95 backdrop-blur-sm border-t border-border-color p-6 md:p-8 lg:px-24 transition-all focus-within:bg-surface z-20">
          <div class="max-w-[700px] mx-auto">
            <form class="relative group">
              <textarea class="w-full bg-transparent border-0 resize-none font-serif-body text-base md:text-lg text-text-main placeholder:text-muted/60 p-0 focus:ring-0 overflow-hidden min-h-[60px] transition-colors" placeholder="기억하고 싶은 문장이나 감상을 기록해보세요..." rows="2"></textarea>
              <div class="absolute bottom-0 left-1/2 -translate-x-1/2 w-0 h-[1px] bg-primary transition-all duration-300 ease-in-out group-focus-within:w-full"></div>
              <div class="flex justify-between items-center mt-4 opacity-0 group-focus-within:opacity-100 transition-opacity duration-300">
                <div class="flex gap-4 text-muted">
                  <button class="hover:text-[#1E3F20] transition-colors flex items-center justify-center p-1" title="페이지 번호" type="button">
                    <span class="material-symbols-outlined text-[20px]">bookmark</span>
                  </button>
                </div>
                <button class="bg-[#1E3F20] text-surface font-sans font-medium text-sm px-6 py-3 hover:bg-text-main transition-colors uppercase tracking-wider" type="submit">
                  저장하기
                </button>
              </div>
            </form>
          </div>
        </div>
      </main>
    </div>
  </div>
</template>

<style scoped>
.prose-custom p {
  font-family: var(--font-serif-body);
  font-size: 16px;
  line-height: 1.8;
  color: var(--color-text-main);
}

.prose-custom blockquote {
  font-family: var(--font-serif-body);
  font-size: 18px;
  font-style: italic;
  border-left: 2px solid var(--color-primary);
  padding-left: 1.5rem;
  margin-top: 1.5rem;
  margin-bottom: 1.5rem;
  color: var(--color-text-main);
}

textarea:focus {
  outline: none;
  box-shadow: none;
  border-bottom: 1px solid var(--color-primary);
}
</style>
