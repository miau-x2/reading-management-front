<script setup>
import SiteFooter from '../components/SiteFooter.vue'
</script>

<template>
  <div class="bg-surface text-on-surface min-h-screen flex flex-col relative">
    <header class="absolute top-0 left-0 px-6 md:px-12 py-5 md:py-6 z-10">
      <div class="text-left">
        <a class="text-xl md:text-2xl font-headline font-bold tracking-tighter text-primary whitespace-nowrap" href="#/landing">READING MANAGEMENT</a>
      </div>
    </header>

    <main class="flex-grow flex flex-col items-center justify-center px-6 py-24 md:py-32 lg:py-40">
      <div class="mb-16 md:mb-20 text-center">
        <h2 class="font-headline text-3xl md:text-4xl lg:text-5xl text-primary mb-2">회원가입</h2>
      </div>

      <div class="w-full max-w-sm md:max-w-md lg:max-w-lg bg-transparent p-0">
        <form class="space-y-10 md:space-y-12">
          <div class="relative">
            <label class="block font-label text-[10px] md:text-[11px] tracking-[0.1em] uppercase text-outline mb-2" for="signup-id">아이디</label>
            <input
              id="signup-id"
              class="w-full bg-transparent border-t-0 border-x-0 border-b border-outline-variant focus:border-primary focus:ring-0 px-0 py-2 text-primary font-body text-base md:text-lg placeholder:text-surface-dim transition-all duration-300"
              placeholder="your_unique_id"
              required
              type="text"
            />
          </div>

          <div class="relative">
            <label class="block font-label text-[10px] md:text-[11px] tracking-[0.1em] uppercase text-outline mb-2" for="signup-email">이메일</label>
            <input
              id="signup-email"
              class="w-full bg-transparent border-t-0 border-x-0 border-b border-outline-variant focus:border-primary focus:ring-0 px-0 py-2 text-primary font-body text-base md:text-lg placeholder:text-surface-dim transition-all duration-300"
              placeholder="archivist@library.com"
              required
              type="email"
            />
          </div>

          <div class="relative">
            <label class="block font-label text-[10px] md:text-[11px] tracking-[0.1em] uppercase text-outline mb-2" for="signup-password">비밀번호</label>
            <input
              id="signup-password"
              class="w-full bg-transparent border-t-0 border-x-0 border-b border-outline-variant focus:border-primary focus:ring-0 px-0 py-2 text-primary font-body text-base md:text-lg placeholder:text-surface-dim transition-all duration-300"
              placeholder="••••••••"
              required
              type="password"
            />
          </div>

          <div class="pt-8 md:pt-10">
            <button class="w-full bg-[#1E3F20] text-white py-5 px-8 font-label text-[12px] md:text-[13px] tracking-[0.2em] uppercase transition-all duration-300 hover:bg-primary active:scale-[0.98]" type="submit">
              JOIN
            </button>
          </div>
        </form>

        <div class="mt-12 md:mt-16 text-center">
          <p class="font-body text-xs md:text-sm text-on-surface-variant mb-4">이미 계정이 있으신가요?</p>
          <a class="inline-block font-label text-[10px] md:text-[11px] tracking-[0.15em] uppercase text-primary border-b border-primary pb-1 hover:opacity-60 transition-opacity" href="#/login">
            Login
          </a>
        </div>
      </div>
    </main>

    <SiteFooter />
  </div>
</template>
