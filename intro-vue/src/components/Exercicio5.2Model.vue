<script setup>
import { ref, computed } from 'vue'

const peso = ref('')
const altura = ref('')

const imc = computed(() => {
  const p = parseFloat(peso.value)
  const a = parseFloat(altura.value)
  if (!p || !a) return ''
  return (p / (a * a)).toFixed(2)
})

const classificacao = computed(() => {
  const valor = parseFloat(imc.value)
  if (!valor) return ''
  if (valor < 18.5) return 'Abaixo do peso'
  if (valor < 25) return 'Peso normal'
  if (valor < 30) return 'Sobrepeso'
  return 'Obeso'
})
</script>

<template>
  <div>
    <h2>Calculadora de IMC</h2>
    <div>
      <label>Peso (kg):</label>
      <input type="number" v-model="peso" step="0.01" />
    </div>
    <div>
      <label>Altura (m):</label>
      <input type="number" v-model="altura" step="0.01" />
    </div>
    <div v-if="imc">
      <p><strong>IMC:</strong> {{ imc }}</p>
      <p><strong>Classificação:</strong> {{ classificacao }}</p>
    </div>
  </div>
</template>