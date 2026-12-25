<script setup lang="ts">
import '@knadh/oat/oat.min.css'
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
    ],
  })
}
</script>

<template>
  <NuxtRouteAnnouncer />

  <AppHeader />

  <main id="main">
    <NuxtPage />
  </main>

  <AppFooter />
</template>
