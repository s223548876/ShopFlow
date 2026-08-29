<script setup lang="ts">
import { Alert, AlertDescription, AlertTitle } from '@/components/ui/alert'

defineProps<{
  message: string
  title?: string
  variant?: 'default' | 'destructive'
}>()
</script>

<template>
  <Alert v-if="message" :variant="variant ?? 'destructive'" class="mb-5">
    <AlertTitle v-if="title">{{ title }}</AlertTitle>
    <AlertDescription>{{ message }}</AlertDescription>
  </Alert>
</template>
