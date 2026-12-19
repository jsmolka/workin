<template>
  <form
    class="bg-shade-8 border-shade-6 flex items-center gap-2 rounded-full border p-1 pl-3"
    @submit.prevent="submit"
  >
    <label class="sr-only" for="message-writer-input">Your message</label>
    <input
      id="message-writer-input"
      v-model="draft"
      class="placeholder:text-shade-3 text-shade-2 min-w-0 flex-1 bg-transparent leading-relaxed outline-none"
      placeholder="Write a message…"
      type="text"
      autocomplete="off"
    />
    <Button
      type="submit"
      size="icon"
      :variant="draft.trim() ? 'default' : 'ghost'"
      class="rounded-full"
      :disabled="!draft.trim()"
      aria-label="Send message"
    >
      <PhArrowUp class="size-4" aria-hidden="true" />
    </Button>
  </form>
</template>

<script setup>
import { Button } from '@/components/ui/button';
import { PhArrowUp } from '@phosphor-icons/vue';

const draft = defineModel({ type: String, default: '' });
const emit = defineEmits(['submit']);

const submit = () => {
  if (draft.value.trim()) {
    emit('submit');
  }
};
</script>
