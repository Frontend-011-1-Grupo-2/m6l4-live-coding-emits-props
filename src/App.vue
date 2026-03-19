<script setup>
import { ref } from 'vue';
import EjemploComposition from './components/EjemploComposition.vue';
import FormularioContacto from './components/FormularioContacto.vue';
import AlertComponent from './components/AlertComponent.vue';

const mensajeConfirmacion = ref({
  mensaje: '',
  tipo: '',
  mostrar: false
})

const onSubmitForm = (data) => {
  // limpiar alert antiguo
  mensajeConfirmacion.value = {
    mensaje: '',
    tipo: '',
    mostrar: false
  }

  console.log('Recibiendo evento personalizado en el padre...')
  if (data.email && data.mensaje) {
    mensajeConfirmacion.value = {
      mensaje: `Mensaje de ${data.email} enviado correctamente`,
      tipo: 'success',
      mostrar: true
    }
  } else {
    mensajeConfirmacion.value = {
      mensaje: 'Hubo un error al enviar mensaje',
      tipo: 'danger',
      mostrar: true
    }
  }
}
</script>

<template>
  <main class="container my-5">
    <AlertComponent :tipo="mensajeConfirmacion.tipo" :mensaje="mensajeConfirmacion.mensaje"
      :mostrar="mensajeConfirmacion.mostrar" @toggle="mensajeConfirmacion.mostrar = false" />
    <EjemploComposition />
    <hr class="my-5">
    <FormularioContacto @submitForm="onSubmitForm" />
  </main>
</template>

<style scoped></style>
