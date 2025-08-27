<script setup>
import { ref } from 'vue'

const estado = ref('inativo') // começa como inativo

function avancarEstado() {
  if (estado.value === 'inativo') {
    estado.value = 'carregando'
    setTimeout(() => {
      estado.value = 'ativo'
    }, 1200)
  } else if (estado.value === 'ativo') {
    estado.value = 'inativo'
  }
  // Se estiver carregando, não faz nada (botão fica desabilitado)
}
</script>

<template>
  <div>
    <button
      :class="{
        ativo: estado === 'ativo',
        inativo: estado === 'inativo',
        carregando: estado === 'carregando'
      }"
      :disabled="estado === 'carregando'"
      @click="avancarEstado"
    >
      <span v-if="estado === 'ativo'">Ativo</span>
      <span v-else-if="estado === 'inativo'">Inativo</span>
      <span v-else>Carregando...</span>
    </button>
  </div>
</template>

<style scoped>
.ativo {
  background: #4caf50;
  color: white;
  border: 2px solid #388e3c;
}
.inativo {
  background: #f44336;
  color: white;
  border: 2px solid #b71c1c;
}
.carregando {
  background: #ffeb3b;
  color: #333;
  border: 2px dashed #fbc02d;
  animation: pulse 1s infinite;
}
@keyframes pulse {
  0% { opacity: 1; }
  50% { opacity: 0.6; }
  100% { opacity: 1; }
}
button {
  margin-right: 0.5em;
  padding: 0.5em 1em;
  font-weight: bold;
  cursor: pointer;
}
button:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}
</style>