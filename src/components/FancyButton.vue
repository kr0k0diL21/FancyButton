<script setup lang="ts">
import { ref } from 'vue'
const hover = ref(false)
</script>

<template>
  <button
    @mouseenter="hover = true"
    @mouseleave="hover = false"
    class="px-6 py-3 bg-blue-600 text-white font-semibold rounded-lg shadow-md hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 transition-colors duration-200"
  >
    <slot name="icon" :hover="hover">😩</slot>
    <slot></slot>
  </button>
  {{ hover }}
</template>
