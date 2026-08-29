<script setup lang="ts">
import { Skeleton } from '@/components/ui/skeleton'

withDefaults(defineProps<{ rows?: number }>(), { rows: 5 })
</script>

<template>
  <div class="skeleton-stack" aria-label="載入中">
    <Skeleton v-for="row in rows" :key="row" class="h-10 w-full" />
  </div>
</template>
