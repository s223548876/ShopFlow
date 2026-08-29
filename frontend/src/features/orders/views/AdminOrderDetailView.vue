<script setup lang="ts">
import { onMounted, ref } from 'vue'
import { toast } from 'vue-sonner'
import { useRoute } from 'vue-router'

import AppAlert from '@/components/app/AppAlert.vue'
import AppSkeletonRows from '@/components/app/AppSkeletonRows.vue'
import StatusBadge from '@/components/app/StatusBadge.vue'
import {
  AlertDialog,
  AlertDialogAction,
  AlertDialogCancel,
  AlertDialogContent,
  AlertDialogDescription,
  AlertDialogFooter,
  AlertDialogHeader,
  AlertDialogTitle,
} from '@/components/ui/alert-dialog'
import { Button } from '@/components/ui/button'
import { Empty, EmptyHeader, EmptyTitle } from '@/components/ui/empty'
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
import { getAdminOrder, updateAdminOrderStatus } from '../api'
import { adminNextStatuses, statusBadgeVariant, statusLabel } from '../status'
import type { AdminOrderResponse, OrderStatus } from '../types'

const route = useRoute()
const orderId = Number(route.params.id)
const order = ref<AdminOrderResponse | null>(null)
const loading = ref(false)
const updatingStatus = ref<OrderStatus | null>(null)
const statusToConfirm = ref<OrderStatus | null>(null)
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
    order.value = await getAdminOrder(orderId)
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

async function updateStatus(nextStatus: OrderStatus): Promise<void> {
  updatingStatus.value = nextStatus
  try {
    await refreshAfter(() => updateAdminOrderStatus(orderId, nextStatus), loadOrder)
    toast.success('訂單狀態已更新')
  } catch (error) {
    toast.error(apiErrorMessage(error))
  } finally {
    updatingStatus.value = null
    statusToConfirm.value = null
  }
}

function requestStatusUpdate(nextStatus: OrderStatus): void {
  if (nextStatus === 'CANCELLED') {
    statusToConfirm.value = nextStatus
    return
  }
  void updateStatus(nextStatus)
}

onMounted(loadOrder)
</script>

<template>
  <Empty v-if="notFound">
    <EmptyHeader>
      <EmptyTitle>找不到訂單</EmptyTitle>
    </EmptyHeader>
    <RouterLink class="secondary-link" to="/admin/orders">返回訂單管理</RouterLink>
  </Empty>
  <section v-else aria-labelledby="admin-order-title">
    <AppAlert :message="message" />
    <AppSkeletonRows v-if="loading && !order" :rows="7" />
    <article v-if="order" class="order-detail">
      <div class="order-detail-heading">
        <div>
          <p class="eyebrow">Admin order</p>
          <h1 id="admin-order-title">訂單 #{{ order.id }}</h1>
          <p>Customer：{{ order.user.displayName }}（{{ order.user.email }}）</p>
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
        <RouterLink class="secondary-link" to="/admin/orders">返回訂單管理</RouterLink>
        <Button
          v-for="nextStatus in adminNextStatuses(order.status)"
          :key="nextStatus"
          :variant="nextStatus === 'CANCELLED' ? 'destructive' : 'default'"
          :disabled="updatingStatus !== null || loading"
          @click="requestStatusUpdate(nextStatus)"
        >{{ statusLabel(nextStatus) }}</Button>
      </div>
    </article>

    <AlertDialog :open="statusToConfirm === 'CANCELLED'" @update:open="(open) => { if (!open) statusToConfirm = null }">
      <AlertDialogContent>
        <AlertDialogHeader>
          <AlertDialogTitle>確認取消訂單</AlertDialogTitle>
          <AlertDialogDescription>
            取消後將回補商品庫存，確定要取消此訂單嗎？
          </AlertDialogDescription>
        </AlertDialogHeader>
        <AlertDialogFooter>
          <AlertDialogCancel :disabled="updatingStatus !== null">返回</AlertDialogCancel>
          <AlertDialogAction :disabled="updatingStatus !== null" @click="updateStatus('CANCELLED')">
            確認取消
          </AlertDialogAction>
        </AlertDialogFooter>
      </AlertDialogContent>
    </AlertDialog>
  </section>
</template>
