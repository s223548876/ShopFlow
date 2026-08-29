<script setup lang="ts">
import { onMounted, ref } from 'vue'

import AppAlert from '@/components/app/AppAlert.vue'
import AppPagination from '@/components/app/AppPagination.vue'
import AppSelect from '@/components/app/AppSelect.vue'
import AppSkeletonRows from '@/components/app/AppSkeletonRows.vue'
import StatusBadge from '@/components/app/StatusBadge.vue'
import { Button } from '@/components/ui/button'
import { Empty, EmptyDescription, EmptyHeader, EmptyTitle } from '@/components/ui/empty'
import { apiErrorMessage } from '../../../api/errors'
import type { PageResponse } from '../../../api/types'
import { formatAmount, formatDateTime } from '../../../lib/format'
import { getAdminOrders } from '../api'
import { ORDER_STATUSES, statusBadgeVariant, statusLabel } from '../status'
import type { OrderSort, OrderStatus, OrderSummaryResponse } from '../types'

const orders = ref<PageResponse<OrderSummaryResponse> | null>(null)
const status = ref<OrderStatus | ''>('')
const sort = ref<OrderSort>('createdAt,desc')
const page = ref(0)
const loading = ref(false)
const message = ref('')
const statusOptions = [
  { label: '全部狀態', value: 'all' },
  ...ORDER_STATUSES.map((value) => ({ label: statusLabel(value), value })),
]
const sortOptions = [
  { label: '最新建立', value: 'createdAt,desc' },
  { label: '最早建立', value: 'createdAt,asc' },
]

async function loadOrders(): Promise<void> {
  loading.value = true
  message.value = ''
  try {
    orders.value = await getAdminOrders({ status: status.value, page: page.value, size: 20, sort: sort.value })
  } catch (error) {
    message.value = apiErrorMessage(error)
  } finally {
    loading.value = false
  }
}

async function applyFilters(): Promise<void> {
  page.value = 0
  await loadOrders()
}

async function changePage(nextPage: number): Promise<void> {
  page.value = nextPage - 1
  await loadOrders()
}

onMounted(loadOrders)
</script>

<template>
  <section aria-labelledby="admin-orders-title">
    <div class="page-heading">
      <div>
        <p class="eyebrow">Admin orders</p>
        <h1 id="admin-orders-title">訂單管理</h1>
      </div>
      <p v-if="orders">共 {{ orders.totalElements }} 筆訂單</p>
    </div>

    <form class="filter-bar order-filter" @submit.prevent="applyFilters">
      <AppSelect
        :model-value="status || 'all'"
        label="訂單狀態"
        placeholder="全部狀態"
        :options="statusOptions"
        @update:model-value="status = $event === 'all' ? '' : $event as OrderStatus"
      />
      <AppSelect v-model="sort" label="建立時間排序" placeholder="建立時間排序" :options="sortOptions" />
      <Button type="submit">套用</Button>
    </form>

    <AppAlert :message="message" />
    <AppSkeletonRows v-if="loading" :rows="6" />
    <div v-else class="order-list">
      <Empty v-if="orders?.content.length === 0">
        <EmptyHeader>
          <EmptyTitle>找不到符合條件的訂單</EmptyTitle>
          <EmptyDescription>試著調整訂單狀態或排序。</EmptyDescription>
        </EmptyHeader>
      </Empty>
      <RouterLink
        v-for="order in orders?.content ?? []"
        :key="order.id"
        class="order-card"
        :to="`/admin/orders/${order.id}`"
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
