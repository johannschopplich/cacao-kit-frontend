<script setup lang="ts">
import type { KirbyLayout, KirbyLayoutColumnWidth } from 'kirby-types'

defineProps<{
  layouts: KirbyLayout[]
}>()

/** Returns the number of columns this column spans. */
function span(width: KirbyLayoutColumnWidth, columns = 12) {
  const [a = '1', b = '1'] = width.split('/')
  return columns * (Number.parseInt(a) / Number.parseInt(b))
}
</script>

<template>
  <div>
    <section
      v-for="(layout, layoutIndex) in layouts"
      :id="layout.id"
      :key="layout.id"
      class="margin-xl grid"
      style="--gutter: 1.5rem"
    >
      <div
        v-for="(column, index) in layout.columns"
        :key="index"
        class="column"
        :style="`--columns: ${span(column.width)}`"
      >
        <KirbyBlocks :blocks="column.blocks" :is-above-fold="layoutIndex === 0" />
      </div>
    </section>
  </div>
</template>
