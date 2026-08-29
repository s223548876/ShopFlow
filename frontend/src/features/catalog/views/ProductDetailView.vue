<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import { toast } from 'vue-sonner'
import { useRoute, useRouter } from 'vue-router'

import AppAlert from '@/components/app/AppAlert.vue'
import AppSkeletonRows from '@/components/app/AppSkeletonRows.vue'
import { Button } from '@/components/ui/button'
import { Empty, EmptyDescription, EmptyHeader, EmptyTitle } from '@/components/ui/empty'
import { apiErrorMessage, getApiError } from '../../../api/errors'
import { addCartItem } from '../../cart/api'
import { useCartBadgeStore } from '../../cart/store'
import { useAuthStore } from '../../auth/store'
import { formatAmount } from '../../../lib/format'
import { getProduct, type ProductDetailResponse } from '../api'

const route = useRoute()
const router = useRouter()
const auth = useAuthStore()
const cartBadge = useCartBadgeStore()
const product = ref<ProductDetailResponse | null>(null)
const quantity = ref(1)
const loading = ref(false)
const adding = ref(false)
const notFound = ref(false)
const message = ref('')
const productId = Number(route.params.id)
const maxQuantity = computed(() => Math.min(999, product.value?.stock ?? 1))

async function loadProduct(): Promise<void> {
  if (!Number.isSafeInteger(productId) || productId <= 0) {
    notFound.value = true
    return
  }
  loading.value = true
  try {
    product.value = await getProduct(productId)
  } catch (error) {
    if (getApiError(error)?.code === 'PRODUCT_NOT_FOUND') {
      notFound.value = true
    } else {
      message.value = apiErrorMessage(error)
    }
  } finally {
    loading.value = false
  }
}

async function addToCart(): Promise<void> {
  if (!product.value) {
    return
  }
  if (!auth.getValidAccessToken()) {
    await router.push({ name: 'login', query: { redirect: route.fullPath } })
    return
  }
  if (auth.role !== 'CUSTOMER') {
    toast.error('沒有權限使用購物車')
    return
  }

  adding.value = true
  try {
    await addCartItem({ productId: product.value.id, quantity: quantity.value })
    await cartBadge.refreshCartBadge().catch(() => undefined)
    toast.success('已加入購物車')
  } catch (error) {
    toast.error(apiErrorMessage(error))
  } finally {
    adding.value = false
  }
}

onMounted(loadProduct)
</script>

<template>
  <Empty v-if="notFound">
    <EmptyHeader>
      <EmptyTitle>找不到商品</EmptyTitle>
      <EmptyDescription>商品不存在或已停止販售</EmptyDescription>
    </EmptyHeader>
    <RouterLink class="secondary-link" to="/products">返回商品列表</RouterLink>
  </Empty>
  <section v-else aria-labelledby="product-title">
    <AppSkeletonRows v-if="loading" :rows="6" />
    <AppAlert :message="message" />
    <article v-if="product" class="detail-card">
      <div>
        <p class="eyebrow">{{ product.category.name }}</p>
        <h1 id="product-title">{{ product.name }}</h1>
        <p class="product-description">{{ product.description }}</p>
      </div>
      <aside class="purchase-panel">
        <p class="price">{{ formatAmount(product.price) }}</p>
        <p :class="product.stock > 0 ? 'stock-ok' : 'stock-empty'">
          {{ product.stock > 0 ? `庫存 ${product.stock} 件` : '目前無庫存' }}
        </p>
        <input
          v-model.number="quantity"
          class="native-input number-input"
          type="number"
          min="1"
          :max="maxQuantity"
          :disabled="product.stock === 0"
        >
        <Button :disabled="product.stock === 0 || adding" @click="addToCart">加入購物車</Button>
      </aside>
    </article>
  </section>
</template>
