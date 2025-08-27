<script setup>
function mensagem(){
    alert('Trabalho com eventos de clique')
}
</script>
<template>
    <button @click="mensagem">Clique aqui</button>
</template>

<style scoped></style>