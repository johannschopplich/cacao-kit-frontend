<script setup lang="ts">
import '~/assets/css/main.css'

const { locale } = useI18n()

useHead({
  htmlAttrs: {
    lang: locale,
  },
})

if (import.meta.server) {
  useHead({
    link: [
      {
        rel: 'icon',
        href: '/icon.svg',
        type: 'image/svg+xml',
      },
      {
        rel: 'stylesheet',
        href: 'https://cdn.jsdelivr.net/npm/@knadh/oat@1.1.0/oat.min.css',
      },
    ],
  })
}
</script>

<template>
  <AppHeader />

  <main id="main">
    <NuxtPage />
  </main>

  <AppFooter />
</template>
