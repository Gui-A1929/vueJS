<script setup>

const produtos = [
    { nome: 'Arroz', preco: 20.00 },
    { nome: 'Feijão', preco: 10.00 },
    { nome: 'Macarrão', preco: 5.00 },
    { nome: 'Óleo', preco: 8.00 },
    { nome: 'Açúcar', preco: 4.00 }
]
</script>
<template>
      
      <div
        v-for="produto in produtos">
        <h3>{{ produto.nome }}</h3>
        <p> Categoria: {{ produto.categoria }}</p>
        <p> Preço: R$ {{ produto.preco}}</p>
        

      </div>
</template>