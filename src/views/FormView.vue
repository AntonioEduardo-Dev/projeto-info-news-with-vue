<template>
  <div class="max-w-3xl mx-auto">
    <header class="text-center mb-12 space-y-4">
      <span class="eyebrow">Cadastro</span>
      <h1 class="section-title">Torne-se um <span class="text-gradient">membro</span></h1>
      <p class="text-muted text-lg">Preencha seus dados para acessar conteúdos exclusivos.</p>
    </header>

    <div class="panel p-8 md:p-12 relative overflow-hidden">
      <div class="absolute -top-16 -right-16 w-48 h-48 bg-brand/10 rounded-full"></div>

      <form @submit.prevent="handleSubmit" class="grid grid-cols-1 md:grid-cols-2 gap-x-6 gap-y-7 relative z-10">
        <div class="md:col-span-2">
          <label for="name" class="label">Nome completo</label>
          <input id="name" type="text" v-model="formData.name" class="field" placeholder="Ex.: João Silva">
        </div>
        <div class="md:col-span-2">
          <label for="email" class="label">E-mail profissional</label>
          <input id="email" type="email" v-model="formData.email" class="field" placeholder="exemplo@email.com">
        </div>
        <div>
          <label for="city" class="label">Cidade</label>
          <input id="city" type="text" v-model="formData.city" class="field" placeholder="Sua cidade">
        </div>
        <div>
          <label for="state" class="label">Estado</label>
          <select id="state" v-model="formData.state" class="field select-arrow cursor-pointer">
            <option value="">Escolher...</option>
            <option value="SP">São Paulo</option>
            <option value="RJ">Rio de Janeiro</option>
            <option value="MG">Minas Gerais</option>
          </select>
        </div>
        <div class="md:col-span-2">
          <label for="cep" class="label">CEP</label>
          <input id="cep" type="text" v-model="formData.cep" class="field" placeholder="00000-000">
        </div>

        <div class="md:col-span-2 flex flex-col sm:flex-row justify-center gap-4 pt-6">
          <button type="submit" class="btn-primary">Finalizar cadastro</button>
          <button type="button" @click="resetForm" class="btn-secondary">Limpar</button>
        </div>
      </form>
    </div>
  </div>
</template>

<script setup>
import { reactive } from 'vue'
const formData = reactive({
  name: '',
  email: '',
  city: '',
  state: '',
  cep: ''
})
const handleSubmit = () => {
  alert('Cadastro realizado com sucesso!')
}
const resetForm = () => {
  formData.name = ''
  formData.email = ''
  formData.city = ''
  formData.state = ''
  formData.cep = ''
}
</script>
