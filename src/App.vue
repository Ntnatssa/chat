<script setup>
import { ref, onMounted } from 'vue'
import ChatBox from './components/ChatBox.vue';

const isDark = ref(false)

onMounted(() => {
  const saved = localStorage.getItem('theme')
  if (saved) {
    isDark.value = saved === 'dark'
    document.documentElement.classList.toggle('dark', isDark.value)
  }
})

function toggleTheme() {
  isDark.value = !isDark.value
  document.documentElement.classList.toggle('dark', isDark.value)
  localStorage.setItem('theme', isDark.value ? 'dark' : 'light')
}
</script>

<template>
  <ChatBox :toggleTheme='toggleTheme' :isDark='isDark' />
</template>
