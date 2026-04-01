<script setup>
  import ButtonChild from './components/ButtonChild.vue';
</script>

<template>
  <div class="conatiner">
    <div>
      <button class="btn salvar">Salvar</button>
      <button class="btn cancelar">Cancelar</button>
    </div>
    <div>
      <ButtonChild :tipo="'alerta'" :estilo="'btn'">Alerta</ButtonChild>
    </div>
  </div>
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
