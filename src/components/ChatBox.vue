  <script setup>
  import { ref } from 'vue'
  import Message from './Message.vue';
  import InputMessage from './InputMessage.vue';
  import { nextTick } from 'vue';

  const props = defineProps({
    toggleTheme: Function,
    isDark: Boolean
  })

  const messages = ref([
      { text: 'Olá, como posso ajudar?', sender: 'bot'}
  ])

  function sendMessage(text) {
    messages.value.push({ text, sender: 'user' })

    // adiciona loading
    messages.value.push({ text: 'digitando...', sender: 'bot', loading: true })

    setTimeout(() => {
      messages.value = messages.value.filter(m => !m.loading)

      messages.value.push({
        text: getBotResponse(text.toLowerCase()),
        sender: 'bot'
      })

      nextTick(() => {
        const chat = document.querySelector('.chat-box')
        chat.scrollTop = chat.scrollHeight
      })
    }, 800)
  }

  function getBotResponse(msg) {
      if(msg.includes('oi')) return 'Olá, como posso ajudar?'
      if(msg.includes('preço')) return 'Planos a partir de R$49/mês.'
      return 'Desculpe, não entendi.'
  }
  </script>

  <template>
      <div class="layout">
      <!-- Sidebar -->
      <aside class="sidebar">
        <h2>Atendimentos</h2>
        <div class="contact active">Cliente #1</div>
        <div class="contact">Cliente #2</div>
        <div class="contact">Cliente #3</div>
        <button class="theme-toggle" @click="props.toggleTheme">
          {{ props.isDark ? '☀️' : '🌙' }}
        </button>
      </aside>

      <!-- Chat -->
      <div class="chat-container">
        <header class="chat-header">
          <strong>Cliente #1</strong>
          <span class="status">Online</span>
        </header>

        <div class="chat-box">
          <Message
            v-for="(msg, i) in messages"
            :key="i"
            :text="msg.text"
            :sender="msg.sender"
          />
        </div>

        <InputMessage @send="sendMessage" />
      </div>
    </div>
  </template>

  <style>
  .layout {
    display: flex;
    height: 100vh;
    background: #f3f4f6;
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  }

  /* SIDEBAR */
.layout {
  display: flex;
  height: 100vh;
  width: 100vw;
  background: var(--bg-chat);
  overflow: hidden;
}

/* SIDEBAR REPROJETADA */
.sidebar {
  width: 260px;
  background: #111827;
  color: white;
  padding: 20px;
  display: flex;
  flex-direction: column;
  z-index: 100;
  transition: all 0.3s ease;
}

.sidebar-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}

.close-menu {
  display: none; /* Escondido no Desktop */
  background: none;
  border: none;
  color: white;
  font-size: 20px;
}

/* CHAT CONTAINER */
.chat-container {
  flex: 1;
  display: flex;
  flex-direction: column;
  min-width: 0; /* Evita que o flex quebre layout */
}

.header-info {
  display: flex;
  align-items: center;
  gap: 12px;
}

.menu-button {
  display: none; /* Escondido no Desktop */
  background: none;
  border: none;
  font-size: 20px;
  cursor: pointer;
  color: var(--text-main);
}

/* AJUSTES MOBILE (Telas menores que 768px) */
@media (max-width: 767px) {
  .sidebar {
    position: fixed;
    left: -260px; /* Esconde a sidebar para fora da tela */
    height: 100%;
  }

  .sidebar.open {
    left: 0; /* Desliza para dentro */
  }

  .sidebar-overlay {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.5);
    z-index: 99;
  }

  .menu-button, .close-menu {
    display: block;
  }

  .chat-box {
    padding: 10px; /* Menos espaço no mobile */
  }
}

  .sidebar h2 {
    margin-bottom: 20px;
    font-size: 16px;
    font-weight: 600;
    opacity: 0.8;
  }

  /* contatos */
  .contact {
    padding: 12px;
    border-radius: 10px;
    cursor: pointer;
    margin-bottom: 8px;
    transition: all 0.2s ease;
  }

  .contact:hover {
    background: #1f2937;
  }

  .contact.active {
    background: #2563eb;
  }

  .theme-toggle {
    margin-top: auto; /* Empurra o botão para o final da sidebar */
    width: 45px;
    height: 45px;
    border-radius: 12px; /* Design mais quadrado arredondado (estilo moderno) */
    border: 1px solid #374151;
    background: #1f2937;
    color: white;
    font-size: 1.2rem;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  }

  .theme-toggle:hover {
    background: #374151;
    transform: translateY(-2px); /* Efeito de levante */
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.5);
  }

  .theme-toggle:active {
    transform: scale(0.95);
  }

  /* CHAT AREA */
  .chat-container {
    flex: 1;
    display: flex;
    flex-direction: column;
    background: var(--bg-chat); /* Usa a variável definida no style.css */
    transition: background 0.3s ease;
  }

  .chat-header {
    background: var(--bg-chat);
    padding: 14px 20px;
    border-bottom: 1px solid var(--border-color);
    display: flex;
    justify-content: space-between;
    align-items: center;
    color: var(--text-main);
  }

  .status {
    font-size: 12px;
    color: #10b981;
    display: flex;
    align-items: center;
    gap: 6px;
  }

  /* bolinha online */
  .status::before {
    content: '';
    width: 8px;
    height: 8px;
    background: #10b981;
    border-radius: 50%;
  }

  /* CHAT */
  .chat-box {
    flex: 1;
    padding: 20px;
    overflow-y: auto;
    display: flex;
    flex-direction: column;
    scrollbar-width: thin;
    gap: 10px;
  }

  /* scroll bonito */
  .chat-box::-webkit-scrollbar {
    width: 6px;
  }

  .chat-box::-webkit-scrollbar-thumb {
    background: #d1d5db;
    border-radius: 10px;
  }
  </style>