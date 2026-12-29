<script setup lang="ts">
useHead({ titleTemplate: title => (title ? `${title} - Список подарков` : `Список подарков`) })
</script>

<template>
  <UApp>
    <NuxtRouteAnnouncer />
    <NuxtLayout>
      <NuxtPage />
    </NuxtLayout>
  </UApp>
</template>
