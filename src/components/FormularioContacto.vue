<script setup>
import { ref } from 'vue' // ref para declarar una variable como reactiva
// const emit = defineEmits(['submitForm'])
// Forma para validar Emits (eventos personalizados)
const emit = defineEmits({
  submitForm: ({ email, mensaje }) => {
    if (!email || !mensaje) {
      console.warn('Email y mensaje son obligatorios')
      return false
    }
    return true
  }
})

const email = ref('')
const mensaje = ref('')

// Variables de manejo de estado
const loading = ref(false)

const handleSubmit = () => {
  loading.value = true
  setTimeout(() => {
    // emit(nombreDelEvento, datos (opcionales))
    emit('submitForm', { email: email.value, mensaje: mensaje.value })
    loading.value = false
  }, 2000)
}
</script>

<template>
  <form @submit.prevent="handleSubmit">
    <h2>Formulario de contacto</h2>
    <div class="mb-3">
      <label for="email">Email</label>
      <input type="email" name="email" id="email" class="form-control" placeholder="Ej: juanin@mail.com"
        v-model="email">
    </div>
    <div class="mb-3">
      <label class="form-label" for="mensaje">Mensaje</label>
      <textarea class="form-control" name="mensaje" id="mensaje" v-model="mensaje"></textarea>
    </div>
    <button type="submit" class="btn btn-primary" :disabled="loading">
      <span v-if="!loading">Enviar</span>
      <span v-if="loading">Enviando </span>
      <div class="spinner-border spinner-border-sm" role="loading status" v-if="loading">
        <span class="visually-hidden">Loading...</span>
      </div>
    </button>
  </form>
</template>

<style scoped></style>