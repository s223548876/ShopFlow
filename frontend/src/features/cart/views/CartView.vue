<script setup lang="ts">
import { onMounted, ref } from 'vue'
import { toast } from 'vue-sonner'
import { useRouter } from 'vue-router'

import AppAlert from '@/components/app/AppAlert.vue'
import AppSkeletonRows from '@/components/app/AppSkeletonRows.vue'
import StatusBadge from '@/components/app/StatusBadge.vue'
import { Button } from '@/components/ui/button'
import { Empty, EmptyDescription, EmptyHeader, EmptyTitle } from '@/components/ui/empty'
import { apiErrorMessage, getApiError } from '../../../api/errors'
import { formatAmount } from '../../../lib/format'
import { checkoutAndNavigate } from '../../orders/actions'
import { createOrder } from '../../orders/api'
import {
  deleteCartItem,
  getCart,
  updateCartItem,
  type CartItemResponse,
  type CartResponse,
} from '../api'
import { useCartBadgeStore } from '../store'

const cart = ref<CartResponse | null>(null)
const cartBadge = useCartBadgeStore()
const router = useRouter()
const quantities = ref<Record<number, number>>({})
const loading = ref(false)
const pendingItemId = ref<number | null>(null)
const checkoutLoading = ref(false)
const message = ref('')

async function loadCart(): Promise<void> {
  loading.value = true
  message.value = ''
  try {
    cart.value = await getCart()
    cartBadge.setItemCountFromCart(cart.value)
    quantities.value = Object.fromEntries(cart.value.items.map((item) => [item.id, item.quantity]))
  } catch (error) {
    message.value = apiErrorMessage(error)
  } finally {
    loading.value = false
  }
}

async function update(item: CartItemResponse): Promise<void> {
  const quantity = quantities.value[item.id]
  if (!Number.isInteger(quantity) || quantity < 1 || quantity > 999) {
    toast.error('數量必須介於 1 到 999')
    return
  }
  pendingItemId.value = item.id
  try {
    await updateCartItem(item.id, { quantity })
    await loadCart()
    toast.success('數量已更新')
  } catch (error) {
    toast.error(apiErrorMessage(error))
    if (getApiError(error)?.code === 'CART_ITEM_NOT_FOUND') {
      await loadCart()
    }
  } finally {
    pendingItemId.value = null
  }
}

async function remove(itemId: number): Promise<void> {
  pendingItemId.value = itemId
  try {
    await deleteCartItem(itemId)
    await loadCart()
    toast.success('商品已移除')
  } catch (error) {
    toast.error(apiErrorMessage(error))
    if (getApiError(error)?.code === 'CART_ITEM_NOT_FOUND') {
      await loadCart()
    }
  } finally {
    pendingItemId.value = null
  }
}

async function checkout(): Promise<void> {
  if (!cart.value?.items.length || checkoutLoading.value) return
  checkoutLoading.value = true
  try {
    await checkoutAndNavigate(
      async () => {
        const order = await createOrder()
        cartBadge.clearCartBadge()
        return order
      },
      loadCart,
      (orderId) => router.push({ name: 'order-detail', params: { id: orderId } }),
    )
    toast.success('訂單建立成功')
  } catch (error) {
    toast.error(apiErrorMessage(error))
  } finally {
    checkoutLoading.value = false
  }
}

onMounted(loadCart)
</script>

<template>
  <section aria-labelledby="cart-title">
    <div class="page-heading">
      <div>
        <p class="eyebrow">Customer cart</p>
        <h1 id="cart-title">購物車</h1>
      </div>
    </div>
    <AppAlert :message="message" />
    <AppSkeletonRows v-if="loading" :rows="6" />
    <div v-else class="cart-card">
      <Empty v-if="cart?.items.length === 0">
        <EmptyHeader>
          <EmptyTitle>購物車目前是空的</EmptyTitle>
          <EmptyDescription>挑選商品後即可在這裡確認數量與預估總額。</EmptyDescription>
        </EmptyHeader>
        <RouterLink class="secondary-link" to="/products">前往選購商品</RouterLink>
      </Empty>
      <article v-for="item in cart?.items ?? []" :key="item.id" class="cart-row">
        <div class="cart-product">
          <RouterLink :to="`/products/${item.productId}`">{{ item.productName }}</RouterLink>
          <p>目前單價：{{ formatAmount(item.currentUnitPrice) }}</p>
          <StatusBadge v-if="!item.available" label="目前無法購買" variant="destructive" />
        </div>
        <div class="cart-actions">
          <input
            v-model.number="quantities[item.id]"
            class="native-input number-input"
            type="number"
            :min="1"
            :max="999"
            :disabled="!item.available || pendingItemId === item.id"
          >
          <Button
            :disabled="!item.available"
            @click="update(item)"
          >更新</Button>
          <Button variant="destructive" :disabled="pendingItemId === item.id" @click="remove(item.id)">刪除</Button>
        </div>
        <strong class="subtotal">小計 {{ formatAmount(item.subtotal) }}</strong>
      </article>
      <div v-if="cart?.items.length" class="cart-total">
        <span>預估總額</span>
        <strong>{{ formatAmount(cart.estimatedTotal) }}</strong>
        <Button
          :disabled="pendingItemId !== null"
          @click="checkout"
        >{{ checkoutLoading ? '建立中' : '建立訂單' }}</Button>
      </div>
    </div>
    <p class="estimate-note">購物車金額僅供估算；建立訂單時由後端重新確認價格與庫存。</p>
  </section>
</template>
