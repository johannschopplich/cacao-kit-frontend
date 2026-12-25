<script setup lang="ts">
import type { KirbyBlock } from 'kirby-types'

const props = defineProps<{
  block: KirbyBlock<
    'intro',
    {
      text: string
    }
  >
}>()
</script>

<template>
  <h1>
    {{ props.block.content.text }}
  </h1>
  <hr />
</template>

<style scoped>
h1 {
  font-size: var(--text-2);
  margin-block-end: var(--space-5);
}
</style>
