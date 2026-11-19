<template>
  <article class="student-card">
    <div class="student-card__top">
      <img
        v-if="image"
        class="student-card__image"
        :src="image"
        :alt="`${name}'s profile`"
      >
      <div v-else class="student-card__placeholder" aria-hidden="true">
        {{ initials }}
      </div>
    </div>
    <div class="student-card__details">
      <h2>{{ name }}</h2>
      <p class="student-card__id">Student ID: {{ studentId }}</p>
      <dl>
        <div>
          <dt>Course</dt>
          <dd>{{ course }}</dd>
        </div>
        <div>
          <dt>Year level</dt>
          <dd>{{ yearLevel }}</dd>
        </div>
      </dl>
    </div>
  </article>
</template>

<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps<{
  name: string
  studentId: string
  course: string
  yearLevel: string
  image?: string
}>()

const initials = computed(() => props.name
  .trim()
  .split(/\s+/)
  .slice(0, 2)
  .map((part) => part.charAt(0))
  .join('')
  .toUpperCase())
</script>
