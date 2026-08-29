<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import { toast } from 'vue-sonner'

import AppAlert from '@/components/app/AppAlert.vue'
import AppPagination from '@/components/app/AppPagination.vue'
import AppSelect from '@/components/app/AppSelect.vue'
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
import {
  Dialog,
  DialogContent,
  DialogDescription,
  DialogFooter,
  DialogHeader,
  DialogTitle,
} from '@/components/ui/dialog'
import { Empty, EmptyDescription, EmptyHeader, EmptyTitle } from '@/components/ui/empty'
import { Input } from '@/components/ui/input'
import {
  Table,
  TableBody,
  TableCell,
  TableHead,
  TableHeader,
  TableRow,
} from '@/components/ui/table'
import { apiErrorMessage } from '../../../api/errors'
import type { PageResponse } from '../../../api/types'
import { formatAmount, formatDateTime } from '../../../lib/format'
import { getCategories, type CategoryResponse, type ProductSort } from '../../catalog/api'
import { deactivateAdminProduct, getAdminProducts, updateAdminProductStock } from '../api'
import type { AdminProductResponse } from '../types'

const categories = ref<CategoryResponse[]>([])
const products = ref<PageResponse<AdminProductResponse> | null>(null)
const search = ref('')
const categoryId = ref<number | undefined>()
const active = ref<boolean | undefined>()
const sort = ref<ProductSort>('createdAt,desc')
const page = ref(0)
const loading = ref(false)
const message = ref('')
const stockProduct = ref<AdminProductResponse | null>(null)
const stockQuantity = ref<number | undefined>()
const updatingStock = ref(false)
const deletingId = ref<number | null>(null)
const deactivationProduct = ref<AdminProductResponse | null>(null)

const sortOptions: Array<{ label: string; value: ProductSort }> = [
  { label: '最近建立', value: 'createdAt,desc' },
  { label: '最早建立', value: 'createdAt,asc' },
  { label: '名稱 A–Z', value: 'name,asc' },
  { label: '名稱 Z–A', value: 'name,desc' },
  { label: '價格低至高', value: 'price,asc' },
  { label: '價格高至低', value: 'price,desc' },
]

const categoryValue = computed({
  get: () => categoryId.value?.toString() ?? 'all',
  set: (value: string) => {
    categoryId.value = value === 'all' ? undefined : Number(value)
  },
})
const activeValue = computed({
  get: () => active.value === undefined ? 'all' : String(active.value),
  set: (value: string) => {
    active.value = value === 'all' ? undefined : value === 'true'
  },
})
const categoryOptions = computed(() => [
  { label: '全部分類', value: 'all' },
  ...categories.value.map((category) => ({ label: category.name, value: String(category.id) })),
])
const activeOptions = [
  { label: '全部狀態', value: 'all' },
  { label: '啟用', value: 'true' },
  { label: '停用', value: 'false' },
]

async function loadCategories(): Promise<void> {
  try {
    categories.value = await getCategories()
  } catch (error) {
    message.value = apiErrorMessage(error)
  }
}

async function loadProducts(): Promise<void> {
  loading.value = true
  message.value = ''
  try {
    products.value = await getAdminProducts({
      q: search.value,
      categoryId: categoryId.value,
      active: active.value,
      page: page.value,
      size: 20,
      sort: sort.value,
    })
  } catch (error) {
    message.value = apiErrorMessage(error)
  } finally {
    loading.value = false
  }
}

async function applyFilters(): Promise<void> {
  page.value = 0
  await loadProducts()
}

async function changePage(nextPage: number): Promise<void> {
  page.value = nextPage - 1
  await loadProducts()
}

function openStockDialog(product: AdminProductResponse): void {
  stockProduct.value = product
  stockQuantity.value = product.stock
}

function closeStockDialog(): void {
  if (!updatingStock.value) {
    stockProduct.value = null
  }
}

async function setStock(): Promise<void> {
  if (!stockProduct.value || !Number.isSafeInteger(stockQuantity.value) || (stockQuantity.value ?? -1) < 0) return
  updatingStock.value = true
  try {
    await updateAdminProductStock(stockProduct.value.id, stockQuantity.value!)
    await loadProducts()
    stockProduct.value = null
    toast.success('庫存已更新')
  } catch (error) {
    toast.error(apiErrorMessage(error))
  } finally {
    updatingStock.value = false
  }
}

async function deactivate(product: AdminProductResponse): Promise<void> {
  deletingId.value = product.id
  try {
    await deactivateAdminProduct(product.id)
    await loadProducts()
    toast.success('商品已停用')
  } catch (error) {
    toast.error(apiErrorMessage(error))
  } finally {
    deletingId.value = null
    deactivationProduct.value = null
  }
}

onMounted(async () => {
  await Promise.all([loadCategories(), loadProducts()])
})
</script>

<template>
  <section aria-labelledby="admin-products-title">
    <div class="page-heading">
      <div>
        <p class="eyebrow">Admin products</p>
        <h1 id="admin-products-title">商品管理</h1>
      </div>
      <RouterLink class="primary-link admin-create-link" to="/admin/products/new">新增商品</RouterLink>
    </div>

    <form class="filter-bar admin-product-filter" @submit.prevent="applyFilters">
      <Input v-model="search" placeholder="搜尋商品名稱或描述" aria-label="搜尋商品" />
      <AppSelect v-model="categoryValue" label="商品分類" placeholder="全部分類" :options="categoryOptions" />
      <AppSelect v-model="activeValue" label="商品狀態" placeholder="全部狀態" :options="activeOptions" />
      <AppSelect v-model="sort" label="商品排序" placeholder="商品排序" :options="sortOptions" />
      <Button type="submit" :disabled="loading">套用</Button>
    </form>

    <AppAlert :message="message" />
    <AppSkeletonRows v-if="loading" :rows="7" />
    <div v-else class="admin-product-table table-scroll">
      <Empty v-if="products?.content.length === 0">
        <EmptyHeader>
          <EmptyTitle>找不到符合條件的商品</EmptyTitle>
          <EmptyDescription>試著調整搜尋、分類或商品狀態。</EmptyDescription>
        </EmptyHeader>
      </Empty>
      <Table v-else>
        <TableHeader>
          <TableRow>
            <TableHead>商品名稱</TableHead>
            <TableHead>分類</TableHead>
            <TableHead>價格</TableHead>
            <TableHead>庫存</TableHead>
            <TableHead>狀態</TableHead>
            <TableHead>更新時間</TableHead>
            <TableHead>操作</TableHead>
          </TableRow>
        </TableHeader>
        <TableBody>
          <TableRow v-for="product in products?.content ?? []" :key="product.id">
            <TableCell class="font-medium">{{ product.name }}</TableCell>
            <TableCell>{{ product.category.name }}</TableCell>
            <TableCell>{{ formatAmount(product.price) }}</TableCell>
            <TableCell>{{ product.stock }}</TableCell>
            <TableCell>
              <StatusBadge
                :label="product.active ? '啟用' : '停用'"
                :variant="product.active ? 'default' : 'secondary'"
              />
            </TableCell>
            <TableCell>{{ formatDateTime(product.updatedAt) }}</TableCell>
            <TableCell>
              <div class="admin-actions">
                <RouterLink class="secondary-link" :to="`/admin/products/${product.id}/edit`">編輯</RouterLink>
                <Button variant="outline" @click="openStockDialog(product)">設定庫存</Button>
                <Button
                  v-if="product.active"
                  variant="destructive"
                  :disabled="deletingId !== null"
                  @click="deactivationProduct = product"
                >停用</Button>
              </div>
            </TableCell>
          </TableRow>
        </TableBody>
      </Table>
    </div>

    <AppPagination
      v-if="products && products.totalElements > products.size"
      :current-page="products.page + 1"
      :total-pages="products.totalPages"
      @change="changePage"
    />

    <Dialog :open="stockProduct !== null" @update:open="(open) => { if (!open) closeStockDialog() }">
      <DialogContent>
        <DialogHeader>
          <DialogTitle>設定庫存</DialogTitle>
          <DialogDescription v-if="stockProduct">
            {{ stockProduct.name }}目前庫存：{{ stockProduct.stock }}
          </DialogDescription>
        </DialogHeader>
        <input
          v-model.number="stockQuantity"
          class="native-input number-input"
          type="number"
          min="0"
          max="2147483647"
          step="1"
        >
        <p v-if="stockQuantity !== undefined">設定後庫存：{{ stockQuantity }}</p>
        <DialogFooter>
          <Button variant="outline" :disabled="updatingStock" @click="closeStockDialog">取消</Button>
          <Button
            :disabled="!Number.isSafeInteger(stockQuantity) || (stockQuantity ?? -1) < 0 || updatingStock"
            @click="setStock"
          >儲存庫存</Button>
        </DialogFooter>
      </DialogContent>
    </Dialog>

    <AlertDialog
      :open="deactivationProduct !== null"
      @update:open="(open) => { if (!open) deactivationProduct = null }"
    >
      <AlertDialogContent>
        <AlertDialogHeader>
          <AlertDialogTitle>確認停用商品</AlertDialogTitle>
          <AlertDialogDescription v-if="deactivationProduct">
            確定停用「{{ deactivationProduct.name }}」嗎？商品將從公開列表移除，歷史訂單不受影響。
          </AlertDialogDescription>
        </AlertDialogHeader>
        <AlertDialogFooter>
          <AlertDialogCancel :disabled="deletingId !== null">返回</AlertDialogCancel>
          <AlertDialogAction
            :disabled="deletingId !== null || !deactivationProduct"
            @click="deactivationProduct && deactivate(deactivationProduct)"
          >
            確認停用
          </AlertDialogAction>
        </AlertDialogFooter>
      </AlertDialogContent>
    </AlertDialog>
  </section>
</template>
