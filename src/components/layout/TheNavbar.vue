<template>
  <nav class="sticky top-0 z-50 glass-panel border-b border-line">
    <div class="max-w-6xl mx-auto px-3 md:px-6 h-16 flex items-center justify-between gap-2">
      <ul class="flex flex-1 md:flex-none justify-center gap-1 md:gap-2 font-bold uppercase tracking-widest text-[11px] md:text-sm">
        <li v-for="link in navLinks" :key="link.path">
          <router-link
            :to="link.path"
            class="block px-3 md:px-5 py-2 rounded-full text-slate-600 transition-all duration-300 hover:bg-brand-tint hover:text-brand-hover"
            active-class="bg-brand text-white shadow-[var(--shadow-glow)] hover:bg-brand hover:text-white"
          >
            {{ link.name }}
          </router-link>
        </li>
      </ul>

      <div class="hidden md:flex gap-2 items-center">
        <a v-for="social in socials" :key="social.icon" href="#" :aria-label="social.name"
           class="w-9 h-9 rounded-full bg-slate-100 flex items-center justify-center hover:bg-brand hover:-translate-y-0.5 transition-all duration-300 group">
          <img :src="'/images/icons/' + social.icon" class="w-4 h-4 group-hover:brightness-0 group-hover:invert transition-all" :alt="social.name">
        </a>
      </div>
    </div>
  </nav>
</template>

<script setup>
const navLinks = [
  { name: 'Home', path: '/' },
  { name: 'Form', path: '/form' },
  { name: 'About', path: '/about' },
  { name: 'Contact', path: '/contact' },
]
const socials = [
  { name: 'Facebook', icon: 'facebook.svg' },
  { name: 'X', icon: 'x-twitter.svg' },
  { name: 'WhatsApp', icon: 'whatsapp.svg' },
]
</script>
