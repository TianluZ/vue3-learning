<script setup>
import { ref } from "vue"
import TaskInput from "./TaskInput.vue"
import TaskList from "./TaskList.vue"

const taskInput = ref("")
const tasks = ref([])

const addTask = (title) => {
  tasks.value.push({
    id: Date.now(),
    title,
    completed: false
  })
}

const deleteTask = (id) => {
  tasks.value = tasks.value.filter(task => task.id !== id)
}

const toggleTask = (id) => {
  const task = tasks.value.find(task => task.id === id)
  if (task) {
    task.completed = !task.completed
  }
}
</script>

<template>
  <div>
    <h2>任务管理</h2>
    <TaskInput @add="addTask" />
    <TaskList :tasks="tasks"
     @delete="deleteTask" 
     @toggle="toggleTask" />
  </div>
</template>