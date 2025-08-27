<script setup>
import { ref } from 'vue'

const nome = ref('')
const email = ref('')
const idade = ref('')
const bio = ref('')
</script>

<template>
  <div>
    <h2>Formulário de Cadastro</h2>
    <form @submit.prevent>
      <div>
        <label>Nome:</label>
        <input type="text" v-model="nome" />
      </div>
      <div>
        <label>Email:</label>
        <input type="email" v-model="email" />
      </div>
      <div>
        <label>Idade:</label>
        <input type="number" v-model="idade" />
      </div>
      <div>
        <label>Bio:</label>
        <textarea v-model="bio"></textarea>
      </div>
    </form>

    <h3>Preview dos Dados</h3>
    <ul>
      <li><strong>Nome:</strong> {{ nome }}</li>
      <li><strong>Email:</strong> {{ email }}</li>
      <li><strong>Idade:</strong> {{ idade }}</li>
      <li><strong>Bio:</strong> {{ bio }}</li>
    </ul>
  </div>
</template>