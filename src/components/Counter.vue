<script setup>
import { ref } from "vue"

const count = ref(0)

const add = () => {
  count.value++
}

const minus = () => {
  count.value--
}
</script>

<template>
  <div>
    <h2>{{ count }}</h2>
    <button @click="add">+</button>
    <button @click="minus">-</button>
  </div>
</template>