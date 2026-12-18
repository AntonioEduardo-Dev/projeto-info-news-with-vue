<template>
  <div class="space-y-14">
    <section class="text-center space-y-5 pt-2">
      <h1 class="text-6xl md:text-8xl font-black text-ink tracking-tighter leading-none">
        INFO<span class="text-gradient">NEWS</span>
      </h1>
      <div class="flex items-center justify-center gap-4">
        <span class="h-px w-12 bg-brand/40"></span>
        <p class="text-muted uppercase tracking-[0.25em] text-sm font-semibold">Portal de Tecnologia &amp; Inovação</p>
        <span class="h-px w-12 bg-brand/40"></span>
      </div>
    </section>

    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
      <article v-for="(post, index) in posts" :key="post.id"
        :class="['group flex flex-col panel overflow-hidden transition-all duration-500 hover:shadow-[var(--shadow-lift)] hover:-translate-y-2', index === 0 ? 'md:col-span-2 lg:col-span-2' : '']">
        <div class="relative overflow-hidden" :class="index === 0 ? 'aspect-[16/8]' : 'aspect-video'">
          <img :src="post.image" :alt="post.title" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110">
          <span class="absolute top-4 left-4 bg-brand text-white text-[11px] font-bold px-3 py-1 rounded-full uppercase tracking-wider shadow-lg">
            {{ post.category }}
          </span>
          <div class="absolute inset-0 bg-gradient-to-t from-brand-dark/90 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-300 flex items-end p-6">
            <button @click="openNews(post)" class="bg-white text-ink px-4 py-2 rounded-lg font-bold text-sm hover:bg-brand hover:text-white transition-colors">
              Ler notícia completa
            </button>
          </div>
        </div>

        <div class="p-7 flex flex-col gap-3 flex-grow">
          <div class="flex justify-between items-center text-xs font-semibold">
            <span class="text-slate-400">{{ post.date }}</span>
            <span class="text-brand-hover">{{ post.readTime }} min de leitura</span>
          </div>
          <h2 :class="index === 0 ? 'text-3xl md:text-4xl' : 'text-2xl'" class="font-bold text-ink leading-tight group-hover:text-brand-hover transition-colors">
            {{ post.title }}
          </h2>
          <p class="text-muted leading-relaxed line-clamp-3">{{ post.text }}</p>
          <div class="pt-5 mt-auto border-t border-line">
            <button @click="openNews(post)" class="inline-flex items-center gap-2 text-brand-hover font-bold text-sm hover:gap-3 transition-all duration-300">
              Continuar lendo <span aria-hidden="true">→</span>
            </button>
          </div>
        </div>
      </article>
    </div>
  </div>
</template>

<script setup>
const posts = [
  { id: 1, image: '/images/posts/n2.png', category: 'AI', title: 'Inovações em IA 2026', text: 'A inteligência artificial generativa está atingindo novos patamares, integrando-se organicamente ao fluxo de trabalho corporativo e redefinindo a criatividade humana.', date: 'Há 2 horas', readTime: '5' },
  { id: 2, image: '/images/posts/n1.png', category: 'Vue.js', title: 'O Futuro do Vue.js', text: 'Com a evolução do Composition API e a chegada de novas ferramentas de build, o Vue se consolida como a escolha ideal para dashboards complexos.', date: 'Há 5 horas', readTime: '3' },
  { id: 3, image: '/images/posts/n3.png', category: 'Segurança', title: 'Segurança Digital', text: 'Novas vulnerabilidades de zero-day foram detectadas em protocolos de rede comuns. Saiba como proteger sua infraestrutura agora.', date: 'Ontem', readTime: '8' },
  { id: 4, image: '/images/posts/n1.png', category: 'Cloud', title: 'Cloud Computing', text: 'A migração para arquiteturas serverless está reduzindo custos operacionais em até 40% para startups de médio porte.', date: '2 dias atrás', readTime: '4' },
]

const openNews = (post) => {
  alert(`Abrindo a notícia: ${post.title}\n\n${post.text}\n\n(Simulação: redirecionando para página de detalhes...)`);
}
</script>
