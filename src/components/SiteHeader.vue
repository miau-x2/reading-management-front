<script setup>
import { onBeforeUnmount, onMounted, ref, watch } from 'vue'

defineProps({
  authenticated: {
    type: Boolean,
    default: false,
  },
})

const menuOpen = ref(false)

const items = [
  { key: 'dashboard', label: 'Dashboard', href: '#/dashboard' },
  { key: 'library', label: 'Library', href: '#/library' },
  { key: 'discover', label: 'Discovery', href: '#/discover' },
]

const closeMenu = () => {
  menuOpen.value = false
}

const onResize = () => {
  if (window.innerWidth >= 768) {
    closeMenu()
  }
}

watch(menuOpen, (value) => {
  document.body.classList.toggle('mobile-menu-open', value)
})

onMounted(() => {
  window.addEventListener('resize', onResize)
})

onBeforeUnmount(() => {
  window.removeEventListener('resize', onResize)
  document.body.classList.remove('mobile-menu-open')
})
</script>

<template>
  <nav class="bg-[#FAF9F6]/95 backdrop-blur-sm text-[#07290C] fixed top-0 left-0 right-0 z-50 border-b border-outline-variant/30">
    <div class="flex justify-between items-center w-full px-6 md:px-12 py-5 md:py-6 max-w-screen-2xl mx-auto">
      <div class="flex-1">
        <a class="text-xl md:text-2xl font-headline font-bold tracking-tighter text-primary" href="#/landing">READING MANAGEMENT</a>
      </div>

      <div class="hidden md:flex gap-10 items-center justify-center">
        <a
          v-for="item in items"
          :key="item.key"
          :href="item.href"
          class="text-primary font-label text-[10px] uppercase tracking-[0.2em] transition-opacity duration-300 hover:opacity-60"
        >
          {{ item.label }}
        </a>
      </div>

      <div class="flex-1 flex justify-end items-center gap-4">
        <button
          v-if="authenticated"
          class="hidden md:block bg-primary text-white px-6 py-2.5 text-[10px] uppercase tracking-widest font-label hover:bg-primary/90 transition-all duration-300 active:scale-95"
          type="button"
        >
          LOGOUT
        </button>
        <a
          v-else
          class="hidden md:block bg-primary text-white px-6 py-2.5 text-[10px] uppercase tracking-widest font-label hover:bg-primary/90 transition-all duration-300 active:scale-95"
          href="#/signup"
        >
          나만의 컬렉션 시작하기
        </a>

        <button class="md:hidden flex items-center p-2 text-stone-600 focus:outline-none" @click="menuOpen = !menuOpen">
          <span class="material-symbols-outlined text-[28px]">{{ menuOpen ? 'close' : 'menu' }}</span>
        </button>
      </div>
    </div>

    <div
      id="mobile-menu"
      :class="menuOpen ? 'visible-menu' : 'hidden-menu'"
      class="absolute top-full left-0 w-full bg-[#FAF9F6] border-b border-outline-variant/30 md:hidden z-40 px-6 py-8 flex flex-col gap-6 shadow-sm"
    >
      <div class="flex flex-col gap-6 font-headline uppercase tracking-[0.1em] text-base">
        <a
          v-for="item in items"
          :key="item.key"
          :href="item.href"
          class="text-stone-500 font-medium hover:text-primary transition-colors"
          @click="closeMenu"
        >
          {{ item.label }}
        </a>
      </div>

      <div class="pt-6 border-t border-outline-variant/20">
        <button
          v-if="authenticated"
          class="bg-primary text-white px-8 py-4 text-[10px] uppercase tracking-widest font-label w-full"
          type="button"
          @click="closeMenu"
        >
          LOGOUT
        </button>
        <a
          v-else
          class="bg-primary text-white px-8 py-4 text-[10px] uppercase tracking-widest font-label w-full block text-center"
          href="#/signup"
          @click="closeMenu"
        >
          나만의 컬렉션 시작하기
        </a>
      </div>
    </div>
  </nav>
</template>
