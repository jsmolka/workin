<template>
  <div
    ref="viewport"
    :class="cn('min-h-0 flex-1 overflow-y-auto', props.class)"
    role="log"
    aria-label="Conversation"
    aria-live="polite"
  >
    <div class="flex flex-col gap-4 p-4">
      <slot
        v-for="(message, index) in messages"
        :key="message.id"
        :message="message"
        :index="index"
      />
    </div>
  </div>
</template>

<script setup>
import { cn } from '@/utils/ui';
import { nextTick, onMounted, useTemplateRef, watch } from 'vue';

const props = defineProps({
  class: { required: false },
  messages: { type: Array, required: true },
});

const viewport = useTemplateRef('viewport');

const scrollToBottom = async () => {
  await nextTick();
  const element = viewport.value;
  if (element != null) {
    element.scrollTop = element.scrollHeight;
  }
};

watch(() => props.messages.length, scrollToBottom, { flush: 'post' });
onMounted(scrollToBottom);

defineExpose({ scrollToBottom });
</script>
