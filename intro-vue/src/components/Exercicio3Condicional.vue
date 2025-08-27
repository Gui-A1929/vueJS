<script setup>
let nome = ['Guilherme', 'João', 'Maria'];

</script>
<template>
    <div>
        <h1>Lista de Nomes</h1>
        <ul>
            <li v-for="(nome, index) in nomes">{{ index + 1 }}. {{ nome }}</li>
        </ul>
        
    </div>

</template>

