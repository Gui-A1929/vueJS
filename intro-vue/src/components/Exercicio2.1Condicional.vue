<script setup>
let usuarioLogado = false;

</script>

<template>
   
    <button @click="usuarioLogado = !usuarioLogado">
        {{ usuarioLogado ? 'Sair' : 'Entrar' }}
    </button>
    <p v-if="usuarioLogado">Você está logado</p>
    <p v-else>Você não está logado</p>
</template>

