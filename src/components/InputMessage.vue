<script setup>
import { ref } from 'vue'

const emit = defineEmits(['send'])
const input = ref('')

function handleSend() {
    if (!input.value.trim()) return
    emit('send', input.value)
    input.value = ''
}
</script>

<template>
    <div class="input-area">
        <input v-model="input" @keydown.enter.prevent="handleSend" placeholder="Digite sua mensagem..."/>
        <button @click="handleSend">Enviar</button>
    </div>
</template>

<style scoped>
.input-area {
    max-width: 100%;
    display: flex;
    padding: 15px;
    background: var(--bg-chat);
    border-top: 1px solid var(--border-color);
}

input {
    flex: 1;
    padding: 12px 18px;
    border-radius: 25px;
    border: 1px solid var(--border-color);
    background: var(--bg-app);
    color: var(--text-main);
    outline: none;
}

.input-area button {
    margin-left: 10px;
    padding: 10px 16px;
    border: none;
    border-radius: 20px;
    background: #25d366;
    color: white;
}

button:hover {
    background: #1d4ed8;
}

:deep(.dark) .input-area {
  background: #1f2937;
  border-top: 1px solid #374151;
}

:deep(.dark) input {
  background: #111827;
  color: white;
  border: 1px solid #374151;
}
</style>