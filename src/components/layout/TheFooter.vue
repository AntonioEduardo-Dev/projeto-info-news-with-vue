<template>
  <footer class="bg-brand-dark text-white mt-16">
    <div class="max-w-6xl mx-auto px-6 py-12 flex flex-col items-center gap-6 text-center">
      <p class="text-2xl font-black tracking-tight">INFO<span class="text-brand">NEWS</span></p>
      <div class="flex gap-5">
        <a v-for="s in socials" :key="s.alt" href="#" :aria-label="s.alt" class="w-10 h-10 rounded-full bg-white/5 ring-1 ring-white/10 flex items-center justify-center hover:bg-brand hover:scale-110 transition-all duration-300">
          <img :src="s.src" class="w-5 h-5 brightness-0 invert" :alt="s.alt">
        </a>
      </div>
      <div class="h-px w-16 bg-brand/40"></div>
      <p class="text-sm text-slate-400">INFO NEWS {{ currentYear }} · Todos os direitos reservados</p>
      <p class="text-sm text-slate-500">Autores: Allan 02 · Antonio Eduardo 07 · Daniel 21</p>
    </div>
  </footer>
</template>

<script setup>
const currentYear = new Date().getFullYear()
const socials = [
  { alt: 'Facebook', src: '/images/icons/facebook.svg' },
  { alt: 'X', src: '/images/icons/x-twitter.svg' },
  { alt: 'WhatsApp', src: '/images/icons/whatsapp.svg' },
]
</script>
