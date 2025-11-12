<!-- Deine Seite (z. B. App.vue) -->
<script setup lang="ts">
import FancyButton from './components/FancyButton.vue'
</script>

<template>
  <div
    class="content max-w-md mx-auto mt-16 p-8 bg-white rounded-2xl shadow-xl border border-gray-100 flex flex-col items-center"
  >
    <h2 class="text-2xl font-bold text-gray-800 text-center mb-6">Willkommen!</h2>

    <FancyButton>
        <template #icon="{hover}">
          {{ hover ? '😎' : '😛'}}

        </template>
        Klick mich!
    </FancyButton>
  </div>
</template>
