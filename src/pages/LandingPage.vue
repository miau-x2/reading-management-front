<script setup>
import SiteHeader from '../components/SiteHeader.vue'
import SiteFooter from '../components/SiteFooter.vue'
import { landingFeatures } from '../data/mockData'
</script>

<template>
  <div class="bg-background text-on-surface antialiased">
    <SiteHeader />

    <main class="pt-24 md:pt-32">
      <section class="max-w-screen-2xl mx-auto px-6 md:px-12 py-16 md:py-32 flex flex-col items-center text-center">
        <h1 class="font-headline text-3xl sm:text-4xl md:text-5xl lg:text-6xl tracking-tight leading-tight text-primary mb-8 md:mb-10 max-w-4xl">
          나의 독서 기록을 모아두는 서재
        </h1>
        <p class="font-body text-base md:text-xl text-on-surface-variant max-w-2xl leading-relaxed mb-10 md:mb-12 px-4 md:px-0">
          읽은 책과 남기고 싶은 문장을 기록해 보세요.
        </p>
      </section>

      <section class="bg-surface-container-low border-y border-outline-variant/10">
        <div class="max-w-screen-2xl mx-auto">
          <div class="grid grid-cols-1 lg:grid-cols-3">
            <article
              v-for="feature in landingFeatures"
              :key="feature.title"
              class="p-8 md:p-16 flex flex-col border-outline-variant/20"
              :class="[
                feature.altBackground ? 'bg-surface-container-lowest' : '',
                feature.title !== '감각적인 서재' ? 'border-b lg:border-b-0' : '',
                feature.title !== '감각적인 서재' ? 'lg:border-r' : '',
              ]"
            >
              <div v-if="feature.images" class="mb-8 md:mb-12 aspect-[4/3] overflow-hidden bg-primary-container p-2 flex gap-1">
                <img v-for="image in feature.images" :key="image" :src="image" alt="" class="w-1/2 h-full object-cover" />
              </div>
              <div
                v-else
                class="mb-8 md:mb-12 aspect-[4/3] overflow-hidden"
                :class="feature.boxed ? 'bg-white p-2 shadow-sm' : 'grayscale brightness-90'"
              >
                <img :src="feature.image" alt="" class="w-full h-full object-cover" :class="feature.boxed ? 'grayscale-[20%]' : ''" />
              </div>
              <span class="font-label text-[10px] uppercase tracking-[0.3em] text-primary mb-4 block">{{ feature.volume }}</span>
              <h2 class="font-headline text-2xl md:text-3xl text-primary mb-6">{{ feature.title }}</h2>
              <p class="font-body text-on-surface-variant leading-relaxed text-sm mb-auto">{{ feature.text }}</p>
            </article>
          </div>
        </div>
      </section>

      <section class="py-20 md:py-32 flex flex-col items-center justify-center bg-surface">
        <div class="max-w-3xl text-center px-8 md:px-12">
          <span class="material-symbols-outlined text-4xl text-primary/20 mb-6">auto_stories</span>
          <h2 class="font-headline text-xl md:text-3xl italic text-primary leading-tight mb-10">
            "책은 가장 고요하고 변함없는 친구이자,
            <br class="block md:hidden" />
            가장 쉽게 만날 수 있는
            <br class="block md:hidden" />
            현명한 조언자이다."
          </h2>
          <a class="bg-primary text-white px-10 py-4 text-xs uppercase tracking-widest font-label hover:opacity-90 transition-all inline-block" href="#/signup">
            오늘부터 시작하기
          </a>
        </div>
      </section>
    </main>

    <SiteFooter variant="landing" />
  </div>
</template>
