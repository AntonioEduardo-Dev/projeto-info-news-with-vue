<template>
  <header class="relative w-full overflow-hidden bg-brand-dark">
    <!-- Grade sutil de fundo -->
    <div class="absolute inset-0 opacity-[0.07] [background-image:linear-gradient(#fff_1px,transparent_1px),linear-gradient(90deg,#fff_1px,transparent_1px)] [background-size:40px_40px]"></div>
    <!-- Brilhos animados (animate-pulse preservado) -->
    <div class="absolute -top-24 -left-24 w-96 h-96 bg-brand/25 rounded-full blur-[100px] animate-pulse"></div>
    <div class="absolute -bottom-24 -right-16 w-96 h-96 bg-blue-600/20 rounded-full blur-[100px]"></div>

    <div class="relative z-10 max-w-6xl mx-auto px-4 py-12 md:py-16 flex flex-col items-center gap-5">
      <div class="relative group">
        <div class="absolute -inset-2 bg-gradient-to-r from-brand to-blue-600 rounded-2xl blur-lg opacity-30 group-hover:opacity-60 transition duration-1000 group-hover:duration-200"></div>
        <img src="/images/header.svg" alt="Info-News" class="relative h-20 md:h-28 object-contain rounded-xl transition-transform duration-500 hover:scale-105" />
      </div>
      <p class="text-slate-400 text-sm uppercase tracking-[0.3em] font-semibold">Tecnologia · Inovação · Curadoria</p>
    </div>
  </header>
</template>
