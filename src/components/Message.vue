<script setup>
defineProps({
    text: String,
    sender: String
})
</script>

<template>
    <div :class="['message', sender]">
        <span v-if="text === 'digitando...'">
            <span class="dot"></span>
            <span class="dot"></span>
            <span class="dot"></span>
        </span>
        <span v-else>
            {{ text }}
        </span>
    </div>
</template>

<style scoped>
.message {
    max-width: 100%;
    padding: 10px 14px;
    border-radius: 12px;
    margin-bottom: 10px;
    font-size: 14px;
    animation: fadeIn 0.3s ease;
}

.bot {
    background: var(--border-color); /* Cinza claro no light, grafite no dark */
    color: var(--text-main);
    align-self: flex-start;
}

.user {
    background: #2563eb; /* Azul padrão para o usuário */
    color: white;
    align-self: flex-end;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.dot {
  height: 6px;
  width: 6px;
  margin: 0 2px;
  background: gray;
  border-radius: 50%;
  display: inline-block;
  animation: blink 1.4s infinite both;
  background: var(--text-main); 
  opacity: 0.6;
}

.dot:nth-child(2) {
  animation-delay: 0.2s;
}
.dot:nth-child(3) {
  animation-delay: 0.4s;
}

@keyframes blink {
  0% { opacity: 0.2 }
  20% { opacity: 1 }
  100% { opacity: 0.2 }
}

:deep(.dark) .bot {
  background: #374151;
  color: white;
}

:deep(.dark) .user {
  background: #2563eb;
  color: white;
}
</style>