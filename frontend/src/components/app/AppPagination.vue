<script setup lang="ts">
import { Button } from '@/components/ui/button'

const props = defineProps<{
  currentPage: number
  totalPages: number
}>()

const emit = defineEmits<{
  change: [page: number]
}>()

function pages(): number[] {
  const first = Math.max(1, props.currentPage - 2)
  const last = Math.min(props.totalPages, first + 4)
  const start = Math.max(1, last - 4)
  return Array.from({ length: last - start + 1 }, (_, index) => start + index)
}
</script>

<template>
  <nav v-if="totalPages > 1" class="pagination" aria-label="分頁">
    <Button
      variant="outline"
      size="sm"
      :disabled="currentPage <= 1"
      @click="emit('change', currentPage - 1)"
    >
      上一頁
    </Button>
    <Button
      v-for="page in pages()"
      :key="page"
      :variant="page === currentPage ? 'default' : 'ghost'"
      size="sm"
      :aria-current="page === currentPage ? 'page' : undefined"
      @click="emit('change', page)"
    >
      {{ page }}
    </Button>
    <Button
      variant="outline"
      size="sm"
      :disabled="currentPage >= totalPages"
      @click="emit('change', currentPage + 1)"
    >
      下一頁
    </Button>
  </nav>
</template>
