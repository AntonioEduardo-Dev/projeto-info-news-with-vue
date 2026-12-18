<template>
  <div class="max-w-6xl mx-auto space-y-16">
    <header class="text-center space-y-4">
      <span class="eyebrow">Fale com a gente</span>
      <h1 class="section-title">Conecte-se <span class="text-gradient">conosco</span></h1>
      <p class="text-muted text-lg">Dúvidas, parcerias ou feedbacks? Nossa equipe está pronta para ouvir.</p>
    </header>

    <div class="grid grid-cols-1 lg:grid-cols-5 gap-10 items-start">
      <section class="lg:col-span-2 space-y-5">
        <h2 class="text-2xl font-bold text-ink flex items-center gap-3">
          <span class="w-1.5 h-7 bg-brand rounded-full"></span>
          Time de desenvolvimento
        </h2>
        <div v-for="dev in developers" :key="dev.name"
          class="group panel p-6 flex flex-col gap-3 hover:border-brand hover:-translate-y-1 transition-all duration-300">
          <div class="flex justify-between items-center">
            <p class="font-bold text-lg text-ink group-hover:text-brand-hover transition-colors">{{ dev.name }}</p>
            <span class="text-[10px] font-bold bg-brand-tint text-brand-hover px-2.5 py-1 rounded-full uppercase tracking-wider">Dev</span>
          </div>
          <p class="text-sm text-muted flex items-center gap-2"><span aria-hidden="true">📞</span> {{ dev.phone }}</p>
          <a :href="'mailto:' + dev.email" class="text-sm text-brand-hover font-semibold hover:underline flex items-center gap-2">
            <span aria-hidden="true">✉️</span> {{ dev.email }}
          </a>
        </div>
      </section>

      <section class="lg:col-span-3 panel p-8 md:p-10 space-y-8">
        <div class="text-center space-y-2">
          <h2 class="text-2xl font-bold text-ink">Sua opinião importa</h2>
          <p class="text-muted text-sm">Ajude-nos a construir o melhor portal de notícias.</p>
        </div>

        <form @submit.prevent="handleSubmit" class="space-y-7">
          <div>
            <label for="message" class="label">Mensagem / sugestão</label>
            <textarea id="message" v-model="comment" rows="5" class="field resize-y" placeholder="Como podemos melhorar o Info-News?"></textarea>
          </div>

          <fieldset class="space-y-3">
            <legend class="label text-center w-full">O que você achou da experiência?</legend>
            <div class="grid grid-cols-2 gap-4">
              <label class="cursor-pointer">
                <input type="radio" name="option" value="gostei" v-model="feedback" class="peer sr-only">
                <span class="flex items-center justify-center gap-2 h-full p-4 rounded-2xl border border-line font-bold text-slate-600 transition-all duration-300 hover:bg-brand-light peer-checked:bg-brand peer-checked:text-white peer-checked:border-brand peer-checked:shadow-[var(--shadow-glow)] peer-focus-visible:ring-4 peer-focus-visible:ring-brand/20">
                  ⭐ Excelente
                </span>
              </label>
              <label class="cursor-pointer">
                <input type="radio" name="option" value="nao-gostei" v-model="feedback" class="peer sr-only">
                <span class="flex items-center justify-center gap-2 h-full p-4 rounded-2xl border border-line font-bold text-slate-600 transition-all duration-300 hover:bg-red-50 peer-checked:bg-red-500 peer-checked:text-white peer-checked:border-red-500 peer-checked:shadow-[0_10px_24px_-6px_rgb(239_68_68/0.45)] peer-focus-visible:ring-4 peer-focus-visible:ring-red-500/20">
                  ⚠️ Regular
                </span>
              </label>
            </div>
          </fieldset>

          <button type="submit" class="btn-primary w-full">Enviar feedback</button>
        </form>
      </section>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
const comment = ref('')
const feedback = ref('gostei')
const developers = [
  { name: 'Alan', phone: '9 0000-9007', email: '0000.ana116@gmail.com' },
  { name: 'Antonio Eduardo', phone: '9 0000-2308', email: '0000.adriano69@gmail.com' },
  { name: 'Francisco Daniel', phone: '9 0000-9007', email: '0000.dand@gmail.com' },
]
const handleSubmit = () => {
  alert('Obrigado pelo seu feedback!')
}
</script>
