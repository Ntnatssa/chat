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
    width: 100%;
    display: flex;
    align-items: center; /* Alinha verticalmente */
    padding: 12px 15px;
    background: var(--bg-chat);
    border-top: 1px solid var(--border-color);
    box-sizing: border-box;
}

input {
    flex: 1;
    padding: 12px 18px;
    border-radius: 25px;
    border: 1px solid var(--border-color);
    background: var(--bg-app);
    color: var(--text-main);
    outline: none;
    font-size: 16px; /* Evita zoom automático no iPhone */
    min-width: 0; /* Importante para flex não vazar */
}

.input-area button {
    margin-left: 10px;
    padding: 12px 20px;
    border: none;
    border-radius: 25px;
    background: #25d366;
    color: white;
    font-weight: bold;
    cursor: pointer;
    flex-shrink: 0; /* Impede o botão de amassar */
}

button:hover {
    background: #1d4ed8;
}

@media (max-width: 400px) {
    .input-area button {
        padding: 12px 15px;
        font-size: 14px;
    }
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