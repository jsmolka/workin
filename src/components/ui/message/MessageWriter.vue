<template>
  <form
    class="bg-shade-8 border-shade-6 flex flex-col gap-2 rounded-xs border p-2"
    @submit.prevent="submit"
  >
    <label class="sr-only" for="message-writer-input">Your message</label>
    <textarea
      id="message-writer-input"
      v-model="draft"
      class="placeholder:text-shade-3 text-shade-2 max-h-40 min-h-12 w-full resize-none bg-transparent leading-relaxed outline-none"
      placeholder="Write a message…"
      rows="2"
      @keydown.enter.exact.prevent="submit"
    />
    <div class="flex items-center justify-between">
      <Button
        type="button"
        variant="secondary"
        size="icon"
        class="rounded-full"
        aria-label="Add attachment"
      >
        <PhPlus class="size-4" aria-hidden="true" />
      </Button>
      <Button
        type="submit"
        size="icon"
        class="rounded-full"
        :disabled="!draft.trim()"
        aria-label="Send message"
      >
        <PhArrowUp class="size-4" aria-hidden="true" />
      </Button>
    </div>
    <p class="sr-only">Press Enter to send, or Shift+Enter for a new line.</p>
  </form>
</template>

<script setup>
import { Button } from '@/components/ui/button';
import { PhArrowUp, PhPlus } from '@phosphor-icons/vue';

const draft = defineModel({ type: String, default: '' });
const emit = defineEmits(['submit']);

const submit = () => {
  if (draft.value.trim()) {
    emit('submit');
  }
};
</script>
