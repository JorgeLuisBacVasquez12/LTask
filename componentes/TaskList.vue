<template>
    <ul class="task-list">
      <TaskItem
        v-for="(t, i) in tareas"
        :key="i"
        :tarea="t"
        @delete="$emit('delete', i)"
      />
    </ul>
  </template>
  
  <script setup>
  import TaskItem from './TaskItem.vue'
  
  defineProps({
    tareas: Array
  })
  
  defineEmits(['delete'])
  </script>
  