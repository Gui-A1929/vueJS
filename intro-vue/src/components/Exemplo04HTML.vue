<script setup>
let texto = '<p style="color:blue"> Olá Mundo </p>'
</script>

<template>
    <div v-html="texto"></div>
    <div> {{  texto  }}</div>
</template>