<template>
    <div class="input-group">
      <input
        v-model="texto"
        @keyup.enter="enviar"
        type="text"
        placeholder="Escribe una tarea"
        class="input-task"
      />
      <button @click="enviar" class="btn-add">Agregar</button>
    </div>
  </template>
  
  <script setup>
  import { ref } from 'vue'
  
  const texto = ref('')

  const emit = defineEmits(['add'])
  
  const enviar = () => {
    if (texto.value.trim() !== '') {
      emit('add', texto.value.trim())
      texto.value = ''
    }
  }
  </script>
  