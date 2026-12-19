<template>
  <article class="flex flex-col gap-1" :class="role === 'user' ? 'items-end' : 'items-start'">
    <span class="text-shade-3 px-1 text-xs font-medium">
      <slot name="author">{{ role === 'user' ? 'You' : 'Lacto' }}</slot>
    </span>
    <div
      :class="
        cn(
          'max-w-[85%] rounded-xs px-2 py-1.5 leading-relaxed hyphens-auto whitespace-pre-wrap',
          role === 'user' ? 'bg-brand-3 text-shade-8' : 'bg-shade-7 text-shade-2',
          props.class,
        )
      "
    >
      <slot />
    </div>
  </article>
</template>

<script setup>
import { cn } from '@/utils/ui';

const props = defineProps({
  class: { required: false },
  role: {
    type: String,
    default: 'assistant',
    validator: (role) => ['assistant', 'user'].includes(role),
  },
});
</script>
