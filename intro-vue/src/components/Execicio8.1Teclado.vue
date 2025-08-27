<script setup>
import { ref } from 'vue'

const mensagemKeydown = ref('')
const mensagemKeypress = ref('')
const ultimaTecla = ref('')

function aoKeydown(event) {
  mensagemKeydown.value = `Você pressionou: ${event.key}`
  ultimaTecla.value = event.key
}

function aoKeypress(event) {
  mensagemKeypress.value = `Tecla sendo pressionada: ${event.key}`
}
</script>

<template>
  <div>
    <h3>Exemplo com @keydown</h3>
    <input 
      type="text" 
      placeholder="Digite algo e pressione uma tecla"
      @keydown="aoKeydown"
    />
    <p>{{ mensagemKeydown }}</p>

    <h3>Exemplo com @keypress</h3>
    <input 
      type="text" 
      placeholder="Segure uma tecla"
      @keypress="aoKeypress"
    />
    <p>{{ mensagemKeypress }}</p>

    <h4>Última tecla pressionada: {{ ultimaTecla }}</h4>
  </div>
</template>