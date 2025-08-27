<script setup>
let compras = ['Pão', 'Leite', 'Ovos', 'Frutas'];
</script>

<template>
    <h2>Lista de Compras</h2>
    <ul>
        <li v-for="(compras, index) in compras" :key="index">{{ compras }}</li>
    </ul>
</template>
<style scoped>
.sem-ponto {
  list-style-type: none;
  padding-left: 0;
}

</style>
