<script setup>
let exibir = true;
let media = 8;
</script>

<template>
    <h1 v-if="exibir">Exemplo de Condicional</h1>
    <p v-if="media >= 7">Aprovado</p>
    <p v-else-if="media >=5">Em rcuperação</p>
    <p v-else>Reprovado</p>
</template>