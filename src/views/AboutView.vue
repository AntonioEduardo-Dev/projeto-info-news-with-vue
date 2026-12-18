<template>
  <div class="max-w-5xl mx-auto">
    <header class="text-center mb-16 space-y-5">
      <span class="eyebrow">Quem somos</span>
      <h1 class="section-title md:text-6xl">Sobre o <span class="text-gradient">Info-News</span></h1>
      <p class="text-muted text-xl max-w-2xl mx-auto leading-relaxed">
        Mais do que um portal, somos a ponte entre você e as tendências que moldam o amanhã tecnológico.
      </p>
    </header>

    <div class="grid grid-cols-1 lg:grid-cols-3 gap-10">
      <div class="lg:col-span-2 space-y-6">
        <section class="panel group relative p-8 pl-10 overflow-hidden transition-all duration-500 hover:-translate-y-1 hover:shadow-[var(--shadow-lift)]">
          <span class="absolute left-0 top-0 h-full w-1 bg-line group-hover:bg-brand transition-colors"></span>
          <h2 class="text-3xl font-bold text-ink mb-3">Nossa gênese</h2>
          <p class="text-muted text-lg leading-relaxed">
            O info-news nasceu de uma inquietude acadêmica em um curso técnico de informática.
            O que começou como um desafio de HTML/CSS evoluiu para uma paixão por catalogar a evolução digital.
            Hoje, transformamos a complexidade da TI em informação acessível para todos.
          </p>
        </section>

        <section class="panel group relative p-8 pl-10 overflow-hidden transition-all duration-500 hover:-translate-y-1 hover:shadow-[var(--shadow-lift)]">
          <span class="absolute left-0 top-0 h-full w-1 bg-line group-hover:bg-brand transition-colors"></span>
          <h2 class="text-3xl font-bold text-ink mb-3">A equipe</h2>
          <p class="text-muted text-lg leading-relaxed">
            Somos movidos pela curiosidade. Nossa equipe, composta por <span class="text-brand-hover font-bold">Allan Mariano, Antônio Eduardo e Francisco Daniel</span>,
            trabalha rigorosamente na curadoria de manchetes, garantindo que cada linha publicada seja pautada pela veracidade e relevância.
          </p>
        </section>

        <section class="panel group relative p-8 pl-10 overflow-hidden transition-all duration-500 hover:-translate-y-1 hover:shadow-[var(--shadow-lift)]">
          <span class="absolute left-0 top-0 h-full w-1 bg-line group-hover:bg-brand transition-colors"></span>
          <h2 class="text-3xl font-bold text-ink mb-3">Visão de futuro</h2>
          <p class="text-muted text-lg leading-relaxed">
            Não buscamos apenas cliques, buscamos impacto. Nosso objetivo é democratizar o acesso à informação tecnológica,
            criando uma comunidade onde o conhecimento flui sem barreiras entre especialistas e entusiastas.
          </p>
        </section>
      </div>

      <aside class="relative bg-brand-dark rounded-3xl p-10 text-white overflow-hidden shadow-2xl group lg:sticky lg:top-28 self-start">
        <div class="absolute -bottom-12 -right-12 w-48 h-48 bg-brand/25 rounded-full blur-3xl group-hover:bg-brand/45 transition-all duration-500"></div>
        <div class="relative z-10 space-y-6 text-center">
          <div class="w-20 h-20 bg-brand rounded-2xl flex items-center justify-center text-4xl mx-auto rotate-3 group-hover:rotate-0 transition-transform duration-500 shadow-[var(--shadow-glow)]" aria-hidden="true">🚀</div>
          <h2 class="text-3xl font-black">Missão</h2>
          <p class="text-slate-400 text-lg leading-relaxed italic">
            "Informar com precisão, inspirar com inovação e conectar pessoas ao futuro digital."
          </p>
          <div class="pt-4"><div class="h-1 w-12 bg-brand mx-auto rounded-full"></div></div>
        </div>
      </aside>
    </div>
  </div>
</template>
