<script setup lang="ts">
useSeoMeta({ title: 'Мои списки подарков' })
</script>

<template>
  <UContainer>
    <h1 class="text-2xl font-bold">
      Мои списки подарков
    </h1>
    <UEmpty
      class="mt-8"
      icon="i-lucide-gift"
      title="Здесь пока пусто"
      description="Скоро здесь появится ваши списки подарков"
    />
  </UContainer>
</template>
