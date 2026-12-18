<template>
  <div class="min-h-screen flex flex-col">
    <TheHeader />
    <TheNavbar />
    <main class="flex-grow w-full max-w-6xl mx-auto px-4 md:px-6 py-10 md:py-14">
      <slot />
    </main>
    <TheFooter />
  </div>
</template>

<script setup>
import TheHeader from './TheHeader.vue'
import TheNavbar from './TheNavbar.vue'
import TheFooter from './TheFooter.vue'
</script>
