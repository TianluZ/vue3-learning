<script setup>
import { ref, computed } from "vue"
import TaskInput from "./TaskInput.vue"
import TaskList from "./TaskList.vue"

const taskInput = ref("")
const tasks = ref([])
const filter = ref("all")

const filteredTasks = computed(() => {
  if (filter.value === "completed") {
    return tasks.value.filter(task => task.completed)
  }

  if (filter.value === "active") {
    return tasks.value.filter(task => !task.completed)
  }

  return tasks.value
})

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
    <TaskList :tasks="filteredTasks"
     @delete="deleteTask" 
     @toggle="toggleTask" />
    <button @click="filter = 'all'">
      全部
    </button>
    <button @click="filter = 'completed'">
      已完成
    </button>
    <button @click="filter = 'active'">
      未完成
    </button>
  </div>
</template>