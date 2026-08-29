<script setup lang="ts">
defineProps<{
  error?: string
  inputId?: string
  label: string
}>()
</script>

<template>
  <div class="form-field">
    <label :for="inputId" class="form-label">{{ label }}</label>
    <slot />
    <p v-if="error" class="form-error">{{ error }}</p>
  </div>
</template>
