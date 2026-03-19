<script setup>
const props = defineProps(['tipo', 'mensaje', 'mostrar'])
const emit = defineEmits(['toggle'])

const onClick = () => {
  emit('toggle')
}
</script>

<template>
  <div :class="`alert alert-${tipo} alert-dismissible fade show`" role="alert" v-if="mostrar" aria-live="polite">
    {{ mensaje }}
    <button type="button" class="btn-close" aria-label="Close" @click="onClick"></button>
  </div>
</template>

<style scoped></style>