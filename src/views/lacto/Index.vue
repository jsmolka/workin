<template>
  <section class="flex h-full min-h-0 flex-col">
    <MessageScroller class="flex-1" :messages="messages" v-slot="{ message }">
      <Message :role="message.role">{{ message.text }}</Message>
    </MessageScroller>

    <div class="p-4">
      <MessageWriter v-model="draft" @submit="sendMessage" />
    </div>
  </section>
</template>

<script setup>
import { Message, MessageScroller, MessageWriter } from '@/components/ui/message';
import { ref } from 'vue';

const messages = ref([
  { id: 1, role: 'assistant', text: 'Hi! I’m Lacto. What would you like to work on today?' },
  { id: 2, role: 'user', text: 'Can you help me plan a steady endurance ride?' },
  {
    id: 3,
    role: 'assistant',
    text: 'Absolutely. Start with 10 minutes easy, then ride steadily for 40 minutes at a conversational effort, and finish with 5 minutes easy.',
  },
]);
const draft = ref('');

const sendMessage = () => {
  const text = draft.value.trim();
  if (!text) {
    return;
  }

  messages.value.push({ id: Date.now(), role: 'user', text });
  draft.value = '';
};
</script>
