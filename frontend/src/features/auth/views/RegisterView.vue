<script setup lang="ts">
import { reactive, ref } from 'vue'
import { useRouter } from 'vue-router'

import AppAlert from '@/components/app/AppAlert.vue'
import AppFormField from '@/components/app/AppFormField.vue'
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { apiErrorMessage, fieldErrors } from '../../../api/errors'
import { register } from '../api'

const router = useRouter()
const form = reactive({ email: '', password: '', displayName: '' })
const errors = ref<Record<string, string>>({})
const message = ref('')
const loading = ref(false)

async function submit(): Promise<void> {
  errors.value = {}
  message.value = ''
  loading.value = true
  try {
    await register(form)
    await router.replace({ name: 'login', query: { registered: '1' } })
  } catch (error) {
    errors.value = fieldErrors(error)
    message.value = apiErrorMessage(error)
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <section class="form-card" aria-labelledby="register-title">
    <p class="eyebrow">Create account</p>
    <h1 id="register-title">註冊</h1>
    <AppAlert :message="message" />
    <form @submit.prevent="submit">
      <AppFormField label="顯示名稱" input-id="register-display-name" :error="errors.displayName">
        <Input id="register-display-name" v-model="form.displayName" autocomplete="name" maxlength="100" />
      </AppFormField>
      <AppFormField label="Email" input-id="register-email" :error="errors.email">
        <Input id="register-email" v-model="form.email" type="email" autocomplete="email" maxlength="254" />
      </AppFormField>
      <AppFormField label="密碼（8–72 字元）" input-id="register-password" :error="errors.password">
        <Input
          id="register-password"
          v-model="form.password"
          type="password"
          autocomplete="new-password"
          minlength="8"
          maxlength="72"
        />
      </AppFormField>
      <Button type="submit" :disabled="loading">{{ loading ? '建立中' : '建立帳號' }}</Button>
    </form>
    <p class="form-footer">已有帳號？<RouterLink to="/login">前往登入</RouterLink></p>
  </section>
</template>
