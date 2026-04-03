<script setup>
import { ref } from "vue"
const emit = defineEmits(["add"])
const inputValue = ref("")
const handleAdd = () => {
  if (!inputValue.value) return
  emit("add", inputValue.value)
  inputValue.value = ""
}
</script>
<template>
  <div>
    <input v-model="inputValue" placeholder="输入任务" />
    <button @click="handleAdd">添加</button>
  </div>
</template>