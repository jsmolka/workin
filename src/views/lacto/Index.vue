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

const messageIndex = 0;
const messages = ref(
  [
    [
      { id: 1, role: 'assistant', text: "Hi! I'm Lacto. Are you ready for your next workout?" },
      { id: 2, role: 'user', text: "I'm not feeling good today." },
      {
        id: 3,
        role: 'assistant',
        text: "Ah, the classic pre-workout ailment. If you're genuinely sick, stay off the bike and rest. If you're merely tired, thirty easy minutes beat another hour of self-pity. Be honest: are you unwell or just unmotivated?",
      },
      { id: 4, role: 'user', text: 'Unmotivated...' },
      {
        id: 5,
        role: 'assistant',
        text: "Unmotivated, how original. Good news: motivation is overrated. Just clip in and I'll handle the rest.",
      },
    ],
    [
      { id: 1, role: 'assistant', text: "Hi! I'm Lacto. How can I help you today?" },
      { id: 2, role: 'user', text: 'I want to get faster on the bike!' },
      {
        id: 3,
        role: 'assistant',
        text: "Faster. Groundbreaking. Nobody has ever wanted that before. Still, there's hope: your legs work, they just need a worthy cause. Two interval sessions a week, easy rides in between, and sleep treated with the seriousness of a full-time job. I'll draw up the plan, but even the best plan can't pedal for you.",
      },
    ],
  ][messageIndex],
);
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
