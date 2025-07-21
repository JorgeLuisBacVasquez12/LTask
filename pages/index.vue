<template>
  <div class="container">
    <h1 class="title">Lista de Pendientes</h1>

    <TaskInput @add="agregarTarea" />
    <TaskList :tareas="tareas" @delete="eliminarTarea" />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import TaskInput from '~/componentes/TaskInput.vue'
import TaskList from '~/componentes/TaskList.vue'

const tareas = ref([])

const agregarTarea = (texto) => {
  tareas.value.push(texto)
}

const eliminarTarea = (index) => {
  tareas.value.splice(index, 1)
}
</script>
