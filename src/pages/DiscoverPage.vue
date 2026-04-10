<script setup>
import { ref } from 'vue'
import SiteHeader from '../components/SiteHeader.vue'
import { discoverResults } from '../data/mockData'

const manualEntryOpen = ref(false)
</script>

<template>
  <div class="antialiased min-h-screen flex flex-col items-center relative bg-[#FAF9F6] text-[#2C2C2C]" style="font-family: 'KoPub Batang', 'Noto Serif KR', serif;">
    <SiteHeader authenticated />

    <div class="w-full max-w-4xl px-6 flex flex-col pt-24 md:pt-32 pb-20">
      <div class="mb-10 sm:mb-16 w-full border-b border-[#2C2C2C]/10 max-w-lg mx-auto sm:max-w-none flex flex-col sm:flex-row items-center gap-4 sm:gap-6">
        <div class="flex items-center flex-grow w-full">
          <span class="material-symbols-outlined text-muted mr-4 text-3xl sm:block hidden" style="font-variation-settings: 'wght' 200;">search</span>
          <input
            autofocus
            class="search-input w-full bg-transparent border-none focus:ring-0 text-[24px] sm:text-[32px] font-display font-bold text-text-main py-4 sm:py-6 px-0 placeholder:font-display placeholder:font-normal outline-none sm:text-left text-center"
            placeholder="책 제목, 저자, ISBN 검색"
            type="text"
          />
        </div>
        <button class="mb-4 sm:mb-0 px-6 py-2 border border-border text-muted font-sans text-[11px] tracking-widest hover:bg-stone-100 transition-all duration-300 uppercase whitespace-nowrap" @click="manualEntryOpen = !manualEntryOpen">
          {{ manualEntryOpen ? '검색으로 돌아가기' : '직접 등록' }}
        </button>
      </div>

      <div :class="manualEntryOpen ? 'active' : ''" id="manual-entry-section" class="w-full">
        <div class="border-l-4 border-[#1E3F20] pl-8 py-4 mb-12">
          <h2 class="font-display italic text-3xl text-text-main">Manual Entry</h2>
          <p class="text-muted text-sm mt-2 font-sans tracking-wide">아카이브에 없는 책의 정보를 직접 입력해 추가할 수 있습니다.</p>
        </div>
        <form class="grid grid-cols-1 md:grid-cols-2 gap-x-12 gap-y-10">
          <div class="md:row-span-3 flex flex-col">
            <label class="form-label-minimal mb-4">Cover Image</label>
            <div class="w-full aspect-[2/3] bg-neutral-100 border border-dashed border-stone-300 flex flex-col items-center justify-center cursor-pointer hover:bg-neutral-200 transition-colors group">
              <span class="material-symbols-outlined text-stone-400 text-4xl mb-4 group-hover:text-stone-600" style="font-variation-settings: 'wght' 200;">add_photo_alternate</span>
              <span class="text-stone-400 text-xs font-sans uppercase tracking-widest">이미지 업로드</span>
            </div>
          </div>
          <div class="flex flex-col">
            <label class="form-label-minimal">Book Title (필수)</label>
            <input class="form-input-minimal" placeholder="책 제목을 입력하세요" required type="text" />
          </div>
          <div class="flex flex-col">
            <label class="form-label-minimal">Author (필수)</label>
            <input class="form-input-minimal" placeholder="저자명을 입력하세요" required type="text" />
          </div>
          <div class="flex flex-col">
            <label class="form-label-minimal">ISBN (필수)</label>
            <input class="form-input-minimal" placeholder="ISBN 10자리 또는 13자리" required type="text" />
          </div>
          <div class="flex flex-col">
            <label class="form-label-minimal">Total Pages (필수)</label>
            <input class="form-input-minimal" min="1" placeholder="전체 페이지 수를 입력하세요" required type="number" />
          </div>
          <div class="flex flex-col">
            <label class="form-label-minimal">Translator</label>
            <input class="form-input-minimal" placeholder="번역자(선택)" type="text" />
          </div>
          <div class="flex flex-col">
            <label class="form-label-minimal">Publisher</label>
            <input class="form-input-minimal" placeholder="출판사(선택)" type="text" />
          </div>
          <div class="flex flex-col">
            <label class="form-label-minimal">Release Date</label>
            <input class="form-input-minimal" placeholder="YYYY.MM.DD" type="text" />
          </div>
          <div class="md:col-start-2 pt-6 flex items-center gap-4">
            <button class="flex-1 py-4 bg-[#1E3F20] text-surface font-sans font-medium text-[13px] tracking-widest hover:bg-opacity-90 transition-all duration-300 uppercase" type="submit">
              서재에 추가하기
            </button>
            <button class="flex-1 py-4 bg-transparent text-muted font-sans text-[11px] tracking-widest hover:text-text-main transition-all duration-300 uppercase border border-border" type="button" @click="manualEntryOpen = false">
              취소
            </button>
          </div>
        </form>
        <div class="w-full h-px bg-border my-20"></div>
      </div>

      <div id="search-results-container" class="w-full flex flex-col space-y-12 sm:space-y-10" :style="manualEntryOpen ? { opacity: 0.3, pointerEvents: 'none' } : undefined">
        <div v-for="book in discoverResults" :key="book.title" class="flex flex-row sm:flex-row gap-6 sm:gap-8 pb-10 sm:pb-12 border-b border-border group items-start">
          <div class="w-24 h-36 sm:w-32 sm:h-48 flex-shrink-0 bg-neutral-200 overflow-hidden book-shadow">
            <img :src="book.image" :alt="book.title" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-105" />
          </div>
          <div class="flex flex-col flex-grow justify-between py-1 min-h-[9rem] sm:min-h-0">
            <div>
              <h3 class="font-display font-bold text-[18px] sm:text-[24px] text-text-main leading-tight mb-1 sm:mb-2 mobile-headline">{{ book.title }}</h3>
              <div class="flex flex-wrap items-center gap-x-2 gap-y-1 font-sans text-[12px] sm:text-[14px] text-muted">
                <span class="text-text-main font-medium">{{ book.author }}</span>
                <span class="text-border">|</span>
                <span v-for="(meta, index) in book.meta" :key="`${book.title}-${meta}`">
                  <span>{{ meta }}</span>
                  <span v-if="index < book.meta.length - 1" class="text-border mx-2">|</span>
                </span>
              </div>
              <p class="mt-4 text-muted text-[15px] leading-relaxed max-w-2xl line-clamp-2 sm:block hidden">{{ book.description }}</p>
            </div>
            <div class="mt-4 sm:mt-6">
              <button
                class="w-full sm:w-auto px-6 sm:px-8 py-2.5 sm:py-3 font-sans font-medium text-[11px] sm:text-[13px] tracking-widest transition-all duration-300 border uppercase flex items-center justify-center gap-2"
                :class="book.added ? 'bg-transparent text-muted border-border cursor-default' : 'bg-[#1E3F20] text-surface border-[#1E3F20] hover:bg-opacity-90'"
                :disabled="book.added"
              >
                <span v-if="book.added" class="material-symbols-outlined text-[16px] sm:text-[18px]">check</span>
                {{ book.added ? '서재에 있음' : '서재에 추가' }}
              </button>
            </div>
          </div>
        </div>
      </div>

      <div v-if="!manualEntryOpen" class="mt-12 sm:mt-16 flex justify-center">
        <button class="px-8 sm:px-12 py-3 sm:py-4 border border-border text-muted font-sans text-[13px] sm:text-[14px] tracking-widest hover:bg-text-main hover:text-surface transition-all duration-300 uppercase">
          검색 결과 더보기
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.search-input::placeholder {
  color: #bcbcbc;
}

.book-shadow {
  box-shadow: 10px 10px 20px rgba(0, 0, 0, 0.05), 2px 2px 5px rgba(0, 0, 0, 0.1);
}

#manual-entry-section {
  transition: all 0.5s ease-in-out;
  max-height: 0;
  overflow: hidden;
  opacity: 0;
}

#manual-entry-section.active {
  max-height: 2000px;
  opacity: 1;
  margin-bottom: 5rem;
}

.form-input-minimal {
  background: transparent;
  border: none;
  border-bottom: 1px solid #e5e5e5;
  padding: 0.75rem 0;
  width: 100%;
  font-family: "KoPub Batang", "Noto Serif KR", serif;
  transition: border-color 0.3s;
}

.form-input-minimal:focus {
  outline: none;
  border-bottom: 1px solid #1e3f20;
  box-shadow: none;
}

.form-label-minimal {
  font-family: "Newsreader", serif;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  font-size: 0.75rem;
  color: #8e8e8e;
}
</style>
