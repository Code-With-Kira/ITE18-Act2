<template>
  <button class="app-button" :class="`app-button--${buttonColor}`" type="button" @click="$emit('click')">
    {{ label }}
  </button>
</template>

<script setup lang="ts">
import { computed } from 'vue'

const props = withDefaults(defineProps<{
  label: string
  color?: string
}>(), {
  color: 'green',
})

defineEmits<{
  click: []
}>()

const buttonColor = computed(() => ['green', 'blue', 'orange'].includes(props.color)
  ? props.color
  : 'green')
</script>
