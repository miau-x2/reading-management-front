<script setup>
defineProps({
  variant: {
    type: String,
    default: 'landing',
  },
})
</script>

<template>
  <footer
    v-if="variant === 'home'"
    class="w-full px-6 md:px-12 py-16 flex flex-col md:flex-row justify-between items-center gap-8 bg-[#F4F3F1] border-t border-[#C2C8BE]/20"
  >
    <div class="text-sm font-bold text-[#07290C] font-headline">READING MANAGEMENT</div>
    <div class="flex flex-wrap justify-center gap-8">
      <a class="font-label text-[10px] tracking-widest uppercase text-[#07290C]/50 hover:text-[#07290C] underline decoration-[#07290C]/30 transition-opacity" href="#">
        Terms of Service
      </a>
      <a class="font-label text-[10px] tracking-widest uppercase text-[#07290C]/50 hover:text-[#07290C] underline decoration-[#07290C]/30 transition-opacity" href="#">
        Privacy Policy
      </a>
      <a class="font-label text-[10px] tracking-widest uppercase text-[#07290C]/50 hover:text-[#07290C] underline decoration-[#07290C]/30 transition-opacity" href="#">
        Archival Guidelines
      </a>
    </div>
    <div class="font-label text-[10px] tracking-widest uppercase text-[#07290C]/50">
      © 2024 READING MANAGEMENT. ALL RIGHTS RESERVED.
    </div>
  </footer>

  <footer v-else class="bg-[#F4F3F1] text-[#07290C] border-t border-[#C2C8BE]/20">
    <div class="flex flex-col md:flex-row justify-between items-center w-full px-8 md:px-12 py-12 max-w-screen-2xl mx-auto text-center md:text-left gap-8">
      <div>
        <div class="text-lg font-headline italic text-primary mb-2">READING MANAGEMENT</div>
        <div class="text-[9px] md:text-[10px] uppercase tracking-widest font-label font-medium text-stone-500">
          © 2024 READING MANAGEMENT. PRINTED IN THE DIGITAL ETHER.
        </div>
      </div>
      <div class="flex flex-wrap justify-center gap-6 md:gap-12">
        <a class="text-[10px] uppercase tracking-widest font-label opacity-60 hover:opacity-100 transition-all text-primary" href="#">
          개인정보 처리방침
        </a>
        <a class="text-[10px] uppercase tracking-widest font-label opacity-60 hover:opacity-100 transition-all text-primary" href="#">
          시작 정보
        </a>
      </div>
    </div>
  </footer>
</template>
