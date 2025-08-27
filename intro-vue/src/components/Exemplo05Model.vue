<script setup>
import { ref } from 'vue';
let texto = ref('<p style="color:blue"> Olá Mundo </p>');

</script>
<template>
    <p>Valor do input:{{ texto }}</p>
    <input type="text" v-model="texto">

</template>
    