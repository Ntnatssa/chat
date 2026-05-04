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
    max-width: 85%; /* Ajustado para não ocupar a tela toda */
    padding: 10px 14px;
    border-radius: 15px;
    margin-bottom: 8px;
    font-size: 15px; /* 16px é melhor para leitura mobile */
    line-height: 1.4;
    word-wrap: break-word; /* Evita que palavras grandes quebrem o layout */
}

.bot {
    background: var(--border-color);
    color: var(--text-main);
    align-self: flex-start;
    border-bottom-left-radius: 4px; /* Estilo WhatsApp/Telegram */
}

.user {
    background: #2563eb;
    color: white;
    align-self: flex-end;
    border-bottom-right-radius: 4px;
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