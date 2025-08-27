<script setup>
const textoHTML = '<strong>tEXTO</strong>'
</script>

<template>
  <div>
    <h3>Exibição com Template Syntax</h3>
    <p>{{ textoHTML }}</p>

    <h3>Exibição com v-html</h3>
    <p v-html="textoHTML"></p>
  </div>
</template>