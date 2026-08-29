<script setup lang="ts">
import { storeToRefs } from 'pinia'
import { watch } from 'vue'
import { RouterLink, RouterView } from 'vue-router'
import { useRouter } from 'vue-router'

import { Toaster } from '@/components/ui/sonner'
import { useAuthStore } from './features/auth/store'
import { useCartBadgeStore } from './features/cart/store'

const auth = useAuthStore()
const cartBadge = useCartBadgeStore()
const router = useRouter()
const { accessToken, isAuthenticated, role } = storeToRefs(auth)
const { itemCount } = storeToRefs(cartBadge)

watch([role, accessToken], ([currentRole, token]) => {
  cartBadge.clearCartBadge()
  if (currentRole === 'CUSTOMER' && token) {
    void cartBadge.refreshCartBadge().catch(() => undefined)
  }
}, { immediate: true })

async function logout(): Promise<void> {
  auth.logout()
  cartBadge.clearCartBadge()
  await router.push({ name: 'home' })
}
</script>

<template>
  <header class="site-header">
    <div class="nav-shell">
      <RouterLink class="brand" to="/">
        <span class="brand-mark">SF</span>
        <span>ShopFlow</span>
      </RouterLink>
      <nav aria-label="主要導覽">
        <RouterLink class="nav-link" to="/">首頁</RouterLink>
        <RouterLink class="nav-link" to="/products">商品</RouterLink>
        <RouterLink
          v-if="role === 'CUSTOMER'"
          class="nav-link cart-link"
          to="/cart"
          :aria-label="itemCount > 0 ? `購物車，目前共 ${itemCount} 件商品` : '購物車'"
        >
          購物車
          <span v-if="itemCount > 0" class="cart-badge" data-testid="cart-badge-count">{{ itemCount }}</span>
        </RouterLink>
        <RouterLink v-if="role === 'CUSTOMER'" class="nav-link" to="/orders">我的訂單</RouterLink>
        <RouterLink v-if="role === 'ADMIN'" class="nav-link" to="/admin/products">商品管理</RouterLink>
        <RouterLink v-if="role === 'ADMIN'" class="nav-link" to="/admin/orders">訂單管理</RouterLink>
        <template v-if="!isAuthenticated">
          <RouterLink class="nav-link" to="/login">登入</RouterLink>
          <RouterLink class="nav-link" to="/register">註冊</RouterLink>
        </template>
        <button v-else class="nav-button" type="button" @click="logout">登出</button>
      </nav>
    </div>
  </header>

  <main class="page-shell">
    <RouterView />
  </main>
  <Toaster position="top-right" rich-colors close-button />
</template>
