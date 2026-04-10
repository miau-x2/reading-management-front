<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
import SiteHeader from '../components/SiteHeader.vue'
import SiteFooter from '../components/SiteFooter.vue'
import { detailData, homeData } from '../data/mockData'

const carousel = ref(null)
const canScrollPrev = ref(false)
const canScrollNext = ref(true)

const updateButtons = () => {
  if (!carousel.value) return
  canScrollPrev.value = carousel.value.scrollLeft > 0
  canScrollNext.value = carousel.value.scrollLeft + carousel.value.clientWidth < carousel.value.scrollWidth - 1
}

const scrollCarousel = (direction) => {
  if (!carousel.value) return
  carousel.value.scrollBy({ left: carousel.value.clientWidth * direction, behavior: 'smooth' })
}

const fallbackBookImage = detailData.book.image
const currentBook = computed(() => homeData.currentBook)
const getBookImage = (book) => book?.image || fallbackBookImage

onMounted(() => {
  updateButtons()
  window.addEventListener('resize', updateButtons)
  carousel.value?.addEventListener('scroll', updateButtons)
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', updateButtons)
  carousel.value?.removeEventListener('scroll', updateButtons)
})
</script>

<template>
  <div class="bg-background text-on-background selection:bg-primary-container selection:text-primary-fixed-dim">
    <SiteHeader authenticated />

    <main class="max-w-[1440px] mx-auto px-6 md:px-12 pb-24 pt-24 md:pt-32">
      <header class="py-16 md:py-24 max-w-4xl">
        <h1 class="text-5xl md:text-7xl font-headline italic text-primary leading-tight">{{ homeData.heroTitle }}</h1>
        <p class="mt-6 text-on-surface-variant font-body text-lg max-w-2xl leading-relaxed">{{ homeData.heroText }}</p>
      </header>

      <section class="grid grid-cols-1 md:grid-cols-12 gap-0 bg-surface-container-low mb-32">
        <div class="md:col-span-5 aspect-[3/4] overflow-hidden">
          <img :src="getBookImage(currentBook)" alt="Currently Reading Book Cover" class="w-full h-full object-cover" />
        </div>
        <div class="md:col-span-7 p-8 md:p-16 lg:p-20 flex flex-col justify-center">
          <div class="space-y-2 mb-8">
            <span class="font-label text-[10px] tracking-widest uppercase text-primary/60">현재 읽고 있는 책</span>
            <h2 class="text-4xl md:text-5xl lg:text-6xl font-headline text-primary leading-tight">{{ currentBook.title }}</h2>
            <p class="text-xl font-body italic text-on-surface-variant">{{ currentBook.author }}</p>
          </div>
          <div class="space-y-4 mb-12 max-w-md">
            <div class="flex justify-between items-end font-label text-[12px] tracking-widest uppercase">
              <span>Reading Progress</span>
              <span class="text-primary font-bold">{{ currentBook.progress }}%</span>
            </div>
            <div class="w-full h-[2px] bg-surface-container-highest">
              <div class="h-full bg-primary" :style="{ width: `${currentBook.progress}%` }"></div>
            </div>
          </div>
          <div class="flex flex-col sm:flex-row xl:flex-row gap-4 w-full md:max-w-md">
            <a class="bg-primary-container text-white px-8 py-4 font-label text-[10px] tracking-widest uppercase hover:bg-primary transition-all duration-300 active:scale-[0.98] w-full sm:flex-1 text-center" href="#/book">
              독서 이어가기
            </a>
            <a class="border border-outline-variant/30 bg-transparent text-primary px-8 py-4 font-label text-[10px] tracking-widest uppercase hover:bg-surface-container transition-all duration-300 active:scale-[0.98] w-full sm:flex-1 text-center" href="#/book">
              노트 작성
            </a>
          </div>
        </div>
      </section>

      <section class="grid grid-cols-1 md:grid-cols-3 gap-16 md:gap-8 mb-40">
        <div v-for="stat in homeData.stats" :key="stat.label" class="flex flex-col border-l border-outline-variant/20 pl-8">
          <span class="text-6xl font-headline text-primary mb-2">{{ stat.value }}</span>
          <span class="font-label text-[11px] tracking-[0.2em] uppercase text-on-surface-variant">{{ stat.label }}</span>
        </div>
      </section>

      <section class="relative">
        <div class="flex justify-between items-end mb-16">
          <div>
            <h3 class="text-3xl md:text-4xl font-headline text-primary mb-2">오늘의 추천 도서</h3>
          </div>
          <div class="flex items-center gap-6">
            <div class="flex items-center gap-4">
              <button :disabled="!canScrollPrev" aria-label="Previous items" class="p-2 border border-outline-variant/30 text-primary hover:bg-surface-container transition-all duration-300 active:scale-95 disabled:opacity-30 disabled:pointer-events-none" @click="scrollCarousel(-1)">
                <span class="material-symbols-outlined text-[20px]">arrow_back_ios_new</span>
              </button>
              <button :disabled="!canScrollNext" aria-label="Next items" class="p-2 border border-outline-variant/30 text-primary hover:bg-surface-container transition-all duration-300 active:scale-95 disabled:opacity-30 disabled:pointer-events-none" @click="scrollCarousel(1)">
                <span class="material-symbols-outlined text-[20px]">arrow_forward_ios</span>
              </button>
            </div>
            <a class="font-label text-[10px] tracking-widest uppercase text-primary border-b border-primary/20 pb-1 hover:border-primary transition-all hidden sm:inline-block" href="#/discover">
              View All
            </a>
          </div>
        </div>

        <div ref="carousel" id="carousel-container" class="flex gap-8 md:gap-12 overflow-x-auto snap-x snap-mandatory pb-4">
          <div v-for="book in homeData.recommendations" :key="`${book.title}-${book.author}`" class="min-w-[calc(50%-1rem)] md:min-w-[calc(25%-2.25rem)] group cursor-pointer snap-start">
            <div class="aspect-[3/4] mb-6 bg-surface-container-low transition-colors duration-500 group-hover:bg-surface-container-high overflow-hidden">
              <img :src="getBookImage(book)" :alt="book.title" class="w-full h-full object-cover grayscale-[20%] group-hover:grayscale-0 transition-all duration-700" />
            </div>
            <div class="space-y-1">
              <h4 class="font-headline text-xl text-primary leading-tight">{{ book.title }}</h4>
              <p class="font-body text-sm text-on-surface-variant italic">{{ book.author }}</p>
            </div>
          </div>
        </div>
      </section>
    </main>

    <SiteFooter variant="home" />
  </div>
</template>
