<script setup lang="ts">
import { onMounted, ref } from 'vue'
import { toast } from 'vue-sonner'
import { useRoute } from 'vue-router'

import AppAlert from '@/components/app/AppAlert.vue'
import AppSkeletonRows from '@/components/app/AppSkeletonRows.vue'
import StatusBadge from '@/components/app/StatusBadge.vue'
import { Button } from '@/components/ui/button'
import { Empty, EmptyDescription, EmptyHeader, EmptyTitle } from '@/components/ui/empty'
import {
  Table,
  TableBody,
  TableCell,
  TableHead,
  TableHeader,
  TableRow,
} from '@/components/ui/table'
import { apiErrorMessage, getApiError } from '../../../api/errors'
import { formatAmount, formatDateTime } from '../../../lib/format'
import { refreshAfter } from '../actions'
import { getOrder, payOrder } from '../api'
import { canPayOrder, statusBadgeVariant, statusLabel } from '../status'
import type { OrderResponse } from '../types'

const route = useRoute()
const orderId = Number(route.params.id)
const order = ref<OrderResponse | null>(null)
const loading = ref(false)
const paying = ref(false)
const notFound = ref(false)
const message = ref('')

async function loadOrder(): Promise<void> {
  if (!Number.isSafeInteger(orderId) || orderId <= 0) {
    notFound.value = true
    return
  }
  loading.value = true
  message.value = ''
  try {
    order.value = await getOrder(orderId)
  } catch (error) {
    if (getApiError(error)?.code === 'ORDER_NOT_FOUND') {
      notFound.value = true
    } else {
      message.value = apiErrorMessage(error)
    }
  } finally {
    loading.value = false
  }
}

async function pay(): Promise<void> {
  if (!order.value || !canPayOrder(order.value.status)) return
  paying.value = true
  try {
    await refreshAfter(() => payOrder(orderId), loadOrder)
    toast.success('付款成功')
  } catch (error) {
    toast.error(apiErrorMessage(error))
  } finally {
    paying.value = false
  }
}

onMounted(loadOrder)
</script>

<template>
  <Empty v-if="notFound">
    <EmptyHeader>
      <EmptyTitle>找不到訂單</EmptyTitle>
      <EmptyDescription>訂單不存在或不屬於目前使用者</EmptyDescription>
    </EmptyHeader>
    <RouterLink class="secondary-link" to="/orders">返回訂單列表</RouterLink>
  </Empty>
  <section v-else aria-labelledby="order-title">
    <AppAlert :message="message" />
    <AppSkeletonRows v-if="loading && !order" :rows="7" />
    <article v-if="order" class="order-detail">
      <div class="order-detail-heading">
        <div>
          <p class="eyebrow">Customer order</p>
          <h1 id="order-title">訂單 #{{ order.id }}</h1>
          <p>建立時間：{{ formatDateTime(order.createdAt) }}</p>
          <p v-if="order.paidAt">付款時間：{{ formatDateTime(order.paidAt) }}</p>
        </div>
        <StatusBadge :label="statusLabel(order.status)" :variant="statusBadgeVariant(order.status)" />
      </div>

      <div class="table-scroll">
        <Table>
          <TableHeader>
            <TableRow><TableHead>商品名稱</TableHead><TableHead>單價</TableHead><TableHead>數量</TableHead><TableHead>小計</TableHead></TableRow>
          </TableHeader>
          <TableBody>
            <TableRow v-for="item in order.items" :key="item.productId">
              <TableCell>{{ item.productName }}</TableCell>
              <TableCell>{{ formatAmount(item.unitPrice) }}</TableCell>
              <TableCell>{{ item.quantity }}</TableCell>
              <TableCell>{{ formatAmount(item.subtotal) }}</TableCell>
            </TableRow>
          </TableBody>
        </Table>
      </div>

      <div class="order-total"><span>訂單總額</span><strong>{{ formatAmount(order.totalAmount) }}</strong></div>
      <div class="order-actions">
        <RouterLink class="secondary-link" to="/orders">返回訂單列表</RouterLink>
        <Button
          v-if="canPayOrder(order.status)"
          :disabled="loading"
          @click="pay"
        >{{ paying ? '付款中' : '模擬付款' }}</Button>
      </div>
    </article>
  </section>
</template>
