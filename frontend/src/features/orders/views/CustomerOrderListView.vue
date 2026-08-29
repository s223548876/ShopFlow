<script setup lang="ts">
import { onMounted, ref } from 'vue'

import AppAlert from '@/components/app/AppAlert.vue'
import AppPagination from '@/components/app/AppPagination.vue'
import AppSkeletonRows from '@/components/app/AppSkeletonRows.vue'
import StatusBadge from '@/components/app/StatusBadge.vue'
import { Empty, EmptyDescription, EmptyHeader, EmptyTitle } from '@/components/ui/empty'
import { apiErrorMessage } from '../../../api/errors'
import type { PageResponse } from '../../../api/types'
import { formatAmount, formatDateTime } from '../../../lib/format'
import { getOrders } from '../api'
import { statusBadgeVariant, statusLabel } from '../status'
import type { OrderSummaryResponse } from '../types'

const orders = ref<PageResponse<OrderSummaryResponse> | null>(null)
const page = ref(0)
const loading = ref(false)
const message = ref('')

async function loadOrders(): Promise<void> {
  loading.value = true
  message.value = ''
  try {
    orders.value = await getOrders({ page: page.value, size: 20, sort: 'createdAt,desc' })
  } catch (error) {
    message.value = apiErrorMessage(error)
  } finally {
    loading.value = false
  }
}

async function changePage(nextPage: number): Promise<void> {
  page.value = nextPage - 1
  await loadOrders()
}

onMounted(loadOrders)
</script>

<template>
  <section aria-labelledby="orders-title">
    <div class="page-heading">
      <div>
        <p class="eyebrow">Customer orders</p>
        <h1 id="orders-title">我的訂單</h1>
      </div>
      <p v-if="orders">共 {{ orders.totalElements }} 筆訂單</p>
    </div>

    <AppAlert :message="message" />
    <AppSkeletonRows v-if="loading" :rows="6" />
    <div v-else class="order-list">
      <Empty v-if="orders?.content.length === 0">
        <EmptyHeader>
          <EmptyTitle>目前沒有訂單</EmptyTitle>
          <EmptyDescription>建立訂單後會出現在這裡。</EmptyDescription>
        </EmptyHeader>
      </Empty>
      <RouterLink
        v-for="order in orders?.content ?? []"
        :key="order.id"
        class="order-card"
        :to="`/orders/${order.id}`"
      >
        <div>
          <strong>訂單 #{{ order.id }}</strong>
          <p>{{ formatDateTime(order.createdAt) }}</p>
        </div>
        <StatusBadge :label="statusLabel(order.status)" :variant="statusBadgeVariant(order.status)" />
        <span>共 {{ order.itemCount }} 件</span>
        <strong>{{ formatAmount(order.totalAmount) }}</strong>
      </RouterLink>
    </div>

    <AppPagination
      v-if="orders && orders.totalElements > orders.size"
      :current-page="orders.page + 1"
      :total-pages="orders.totalPages"
      @change="changePage"
    />
  </section>
</template>
