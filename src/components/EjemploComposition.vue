<script setup>
// Composition API
import { ref } from 'vue'

const contador = ref(0) // dentro del paréntesis va el valor inicial de la variable
const incrementarContador = () => {
  contador.value++
}
</script>

<template>
  <div>
    <h1>Contador: {{ contador }}</h1>
    <button @click="incrementarContador">Incrementar</button>
  </div>
</template>

<style scoped></style>