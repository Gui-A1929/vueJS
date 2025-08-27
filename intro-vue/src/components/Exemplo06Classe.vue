<script setup>
let validacao = false
let isError = false
let isActive = true
let isDisable = true

</script>

<template>
    <!-- <p :class="validaco ? 'ok':'falha'">Utilizando a diretiva class</p> -->
    <p :class="{
    'ok': isActive,
    'falha': isError

    }">Teste de diretiva class </p>

    <button :diasbled="isDisable">Clique aqui</button>

</template>

<style scoped>
.ok {
  color: green;
}
.falha {
  color: red;
}

</style>
