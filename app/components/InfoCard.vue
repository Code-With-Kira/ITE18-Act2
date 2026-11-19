<template>
  <article class="info-card">
    <h2>{{ title }}</h2>
    <p>{{ description }}</p>
  </article>
</template>

<script setup lang="ts">
defineProps<{
  title: string
  description: string
}>()
</script>
