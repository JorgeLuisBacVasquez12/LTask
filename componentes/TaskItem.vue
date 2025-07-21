<template>
    <li class="task-item">
      <span>{{ tarea }}</span>
      <button @click="$emit('delete')" class="btn-delete">✕</button>
    </li>
  </template>
  
  <script setup>
  
  defineProps({
    tarea: String
  })
  defineEmits(['delete'])
  </script>
  