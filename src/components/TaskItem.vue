<script setup>
const props = defineProps({
  task: Object
})
const emit = defineEmits(["delete", "toggle"])
</script>

<template>
  <li>
    <input 
    type="checkbox" 
    :checked="task.completed"
    @change="emit('toggle', task.id)">
    <span :style="{textDecoration: task.completed ? 'line-through' : 'none'}">{{task.title}}</span>
    <button @click="emit('delete', task.id)">删除</button>
  </li>
</template>