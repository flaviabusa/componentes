<script setup>
    defineProps(['tipo', 'estilo'])
</script>

<template>
    <button :class="[tipo, estilo]">
        <slot></slot>
    </button>
</template>

<style scoped>
.btn{
    background-color: gray;
    color: white;
    border-radius: 5px;
    padding: 10px 20px;
    border: none;
    cursor: pointer;
    margin: 1px;
  }
  .btn.salvar{
    background-color: green;
  }
  .btn.cancelar{
    background-color: red;
  }
  .btn.alerta{
    background-color: yellow;
    color: black;
  }
</style>