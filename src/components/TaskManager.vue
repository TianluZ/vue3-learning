<script setup>
import { ref } from "vue"

const taskInput = ref("")
const tasks = ref([])

const addTask = () => {
  if (!taskInput.value) return

  tasks.value.push({
    id: Date.now(),
    title: taskInput.value
  })

  taskInput.value = ""
}

const deleteTask = (id) => {
  tasks.value = tasks.value.filter(task => task.id !== id)
}
</script>

<template>
  <div>
    <h2>任务管理</h2>

    <input v-model="taskInput" placeholder="输入任务" />
    <button @click="addTask">添加</button>

    <ul>
      <li v-for="task in tasks" :key="task.id">
        {{ task.title }}
        <button @click="deleteTask(task.id)">删除</button>
      </li>
    </ul>

  </div>
</template>