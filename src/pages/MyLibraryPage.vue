<script setup>
import SiteHeader from '../components/SiteHeader.vue'
import { libraryBooks } from '../data/mockData'
</script>

<template>
  <div class="bg-background-light text-text-main min-h-screen" style="font-family: Newsreader, 'Noto Sans', sans-serif;">
    <SiteHeader authenticated />

    <div class="layout-container flex h-full grow flex-col pt-24 md:pt-32">
      <div class="px-6 lg:px-40 flex flex-1 justify-center py-5">
        <div class="layout-content-container flex flex-col max-w-[960px] flex-1">
          <div class="flex flex-wrap justify-between items-end gap-3 p-4 mb-8">
            <h1 class="text-text-main text-4xl md:text-5xl font-black leading-tight tracking-[-0.033em] min-w-72 font-display">내 서재</h1>
          </div>

          <div class="pb-3 mb-8">
            <div class="flex justify-between items-center border-b border-border-color px-4">
              <div class="flex gap-4 md:gap-8 overflow-x-auto no-scrollbar">
                <a class="flex flex-col items-center justify-center border-b-[3px] border-b-primary text-text-main pb-[13px] pt-4 whitespace-nowrap" href="#">
                  <p class="text-text-main text-xs md:text-sm font-bold leading-normal tracking-[0.015em] uppercase font-body">Reading</p>
                </a>
                <a class="flex flex-col items-center justify-center border-b-[3px] border-b-transparent text-text-muted hover:text-text-main transition-colors pb-[13px] pt-4 whitespace-nowrap" href="#">
                  <p class="text-xs md:text-sm font-bold leading-normal tracking-[0.015em] uppercase font-body">Read</p>
                </a>
                <a class="flex flex-col items-center justify-center border-b-[3px] border-b-transparent text-text-muted hover:text-text-main transition-colors pb-[13px] pt-4 whitespace-nowrap" href="#">
                  <p class="text-xs md:text-sm font-bold leading-normal tracking-[0.015em] uppercase font-body">Want to Read</p>
                </a>
              </div>
              <div class="flex gap-4 ml-4">
                <button aria-label="Grid View" class="text-primary hover:text-primary transition-colors">
                  <span class="material-symbols-outlined text-[24px]">grid_view</span>
                </button>
                <button aria-label="List View" class="text-text-muted hover:text-text-main transition-colors">
                  <span class="material-symbols-outlined text-[24px]">view_list</span>
                </button>
              </div>
            </div>
          </div>

          <div class="px-4">
            <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-x-4 md:gap-x-8 gap-y-8 md:gap-y-12">
              <div v-for="book in libraryBooks" :key="book.title" class="group relative w-full aspect-[3/4] overflow-hidden rounded-sm border border-border-color bg-surface cursor-pointer">
                <div class="w-full h-full bg-cover bg-center" :style="{ backgroundImage: `url('${book.image}')` }"></div>
                <div class="absolute inset-0 bg-surface/95 opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex flex-col items-center justify-center p-4 text-center">
                  <h2 class="font-display text-sm md:text-xl font-bold text-text-main mb-1">{{ book.title }}</h2>
                  <p class="font-body text-[10px] md:text-sm text-text-muted">{{ book.author }}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
