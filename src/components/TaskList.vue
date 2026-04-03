<script setup>
import TaskItem from "./TaskItem.vue"
const props = defineProps({
  tasks: Array
})
const emit = defineEmits(["delete", "toggle"])
</script>

<template>
  <ul>
    <TaskItem v-for="task in tasks" 
    :key="task.id" 
    :task="task" 
    @delete="emit('delete', $event)" 
    @toggle="emit('toggle', $event)" />
  </ul>
</template>