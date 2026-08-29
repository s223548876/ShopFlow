<script setup lang="ts">
import { Badge } from '@/components/ui/badge'

withDefaults(defineProps<{
  label: string
  variant?: 'default' | 'secondary' | 'outline' | 'destructive'
}>(), {
  variant: 'default',
})
</script>

<template>
  <Badge :variant="variant">
    <slot>{{ label }}</slot>
  </Badge>
</template>
