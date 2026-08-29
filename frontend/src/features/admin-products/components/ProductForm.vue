<script setup lang="ts">
import { computed } from 'vue'

import AppFormField from '@/components/app/AppFormField.vue'
import AppSelect from '@/components/app/AppSelect.vue'
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Switch } from '@/components/ui/switch'
import type { CategoryResponse } from '../../catalog/api'
import { isProductFormValid } from '../form'
import type { ProductFormModel } from '../types'

const props = defineProps<{
  categories: CategoryResponse[]
  errors: Record<string, string>
  mode: 'create' | 'edit'
  submitting: boolean
}>()
const emit = defineEmits<{ submit: [] }>()
const form = defineModel<ProductFormModel>({ required: true })
const valid = computed(() => isProductFormValid(form.value, props.mode))
const categoryOptions = computed(() => [
  { label: '選擇分類', value: 'none' },
  ...props.categories.map((category) => ({ label: category.name, value: String(category.id) })),
])
const categoryValue = computed({
  get: () => form.value.categoryId?.toString() ?? 'none',
  set: (value: string) => {
    form.value.categoryId = value === 'none' ? undefined : Number(value)
  },
})
</script>

<template>
  <form @submit.prevent="emit('submit')">
    <AppFormField label="商品名稱" input-id="product-name" :error="errors.name">
      <Input id="product-name" v-model="form.name" maxlength="200" />
    </AppFormField>
    <AppFormField label="商品描述" input-id="product-description" :error="errors.description">
      <textarea
        id="product-description"
        v-model="form.description"
        class="native-textarea"
        maxlength="5000"
      />
    </AppFormField>
    <AppFormField label="分類" :error="errors.categoryId">
      <AppSelect
        v-model="categoryValue"
        label="分類"
        placeholder="選擇分類"
        :options="categoryOptions"
      />
    </AppFormField>
    <AppFormField label="價格" input-id="product-price" :error="errors.price">
      <input
        id="product-price"
        v-model.number="form.price"
        class="native-input number-input"
        type="number"
        min="0.01"
        max="9999999999.99"
        step="0.01"
      >
    </AppFormField>
    <AppFormField v-if="mode === 'create'" label="初始庫存" input-id="product-stock" :error="errors.stock">
      <input
        id="product-stock"
        v-model.number="form.stock"
        class="native-input number-input"
        type="number"
        min="0"
        max="2147483647"
        step="1"
      >
    </AppFormField>
    <AppFormField v-else label="公開販售" :error="errors.active">
      <label class="flex items-center gap-3 text-sm">
        <Switch v-model="form.active" aria-label="公開販售" />
        <span>{{ form.active ? '啟用' : '停用' }}</span>
      </label>
    </AppFormField>
    <div class="form-actions">
      <RouterLink class="secondary-link" to="/admin/products">返回商品管理</RouterLink>
      <Button type="submit" :disabled="!valid || submitting">{{ mode === 'create' ? '建立商品' : '儲存變更' }}</Button>
    </div>
  </form>
</template>
