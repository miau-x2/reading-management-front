<script setup>
import SiteFooter from '../components/SiteFooter.vue'
</script>

<template>
  <div class="min-h-screen flex flex-col font-body bg-surface text-on-surface">
    <header class="absolute top-0 left-0 px-6 md:px-12 py-5 md:py-6 z-10">
      <a class="text-xl md:text-2xl font-headline font-bold tracking-tighter text-primary whitespace-nowrap" href="#/landing">READING MANAGEMENT</a>
    </header>

    <main class="flex-grow flex items-center justify-center px-6 py-12 md:py-24">
      <div class="w-full max-w-md space-y-12">
        <header class="text-center space-y-4">
          <h2 class="font-headline text-3xl md:text-4xl lg:text-5xl tracking-tight text-primary">로그인</h2>
        </header>

        <form class="space-y-8">
          <div class="space-y-2 group">
            <label class="block font-label text-[10px] uppercase tracking-[0.1em] text-on-surface-variant group-focus-within:text-primary transition-colors" for="login-id">
              아이디
            </label>
            <input
              id="login-id"
              class="w-full bg-transparent border-t-0 border-x-0 border-b border-outline-variant focus:border-primary focus:ring-0 px-0 py-3 font-body text-lg transition-all placeholder:text-surface-dim"
              name="username"
              placeholder="Archivist identity"
              type="text"
            />
          </div>

          <div class="space-y-2 group">
            <label class="block font-label text-[10px] uppercase tracking-[0.1em] text-on-surface-variant group-focus-within:text-primary transition-colors" for="login-password">
              비밀번호
            </label>
            <input
              id="login-password"
              class="w-full bg-transparent border-t-0 border-x-0 border-b border-outline-variant focus:border-primary focus:ring-0 px-0 py-3 font-body text-lg transition-all placeholder:text-surface-dim"
              name="password"
              placeholder="••••••••"
              type="password"
            />
          </div>

          <div class="pt-4">
            <button class="w-full bg-primary-container text-white py-5 px-8 font-label uppercase text-xs tracking-[0.2em] hover:bg-primary transition-all duration-300 scale-100 active:scale-95 flex justify-center items-center gap-2" type="submit">
              LOGIN
            </button>
          </div>
        </form>

        <div class="flex flex-col items-center gap-6 pt-4">
          <div class="flex items-center gap-8 text-[10px] font-label uppercase tracking-widest text-on-surface-variant">
            <a class="hover:text-primary transition-colors" href="#">아이디 찾기</a>
            <span class="w-px h-3 bg-outline-variant/30"></span>
            <a class="hover:text-primary transition-colors" href="#">비밀번호 찾기</a>
          </div>
          <div class="pt-8 border-t border-outline-variant/10 w-full text-center">
            <p class="font-body italic text-sm text-on-surface-variant mb-4">계정이 없으신가요?</p>
            <a class="font-label uppercase text-[10px] tracking-[0.1em] text-primary border-b border-primary/20 hover:border-primary transition-all pb-1" href="#/signup">
              Sign Up
            </a>
          </div>
        </div>
      </div>
    </main>

    <SiteFooter />
  </div>
</template>
