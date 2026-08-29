<script setup lang="ts">
import { reactive, ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'

import AppAlert from '@/components/app/AppAlert.vue'
import AppFormField from '@/components/app/AppFormField.vue'
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { apiErrorMessage, fieldErrors } from '../../../api/errors'
import { safeRedirect } from '../jwt'
import { useAuthStore } from '../store'

const route = useRoute()
const router = useRouter()
const auth = useAuthStore()
const form = reactive({ email: '', password: '' })
const errors = ref<Record<string, string>>({})
const message = ref('')
const loading = ref(false)

async function submit(): Promise<void> {
  errors.value = {}
  message.value = ''
  loading.value = true
  try {
    await auth.login(form)
    await router.replace(safeRedirect(route.query.redirect))
  } catch (error) {
    errors.value = fieldErrors(error)
    message.value = apiErrorMessage(error)
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <section class="form-card" aria-labelledby="login-title">
    <p class="eyebrow">Customer access</p>
    <h1 id="login-title">登入</h1>
    <AppAlert
      v-if="route.query.registered === '1'"
      message="註冊完成，請登入"
      variant="default"
    />
    <AppAlert :message="message" />
    <form @submit.prevent="submit">
      <AppFormField label="Email" input-id="login-email" :error="errors.email">
        <Input id="login-email" v-model="form.email" type="email" autocomplete="email" maxlength="254" />
      </AppFormField>
      <AppFormField label="密碼" input-id="login-password" :error="errors.password">
        <Input
          id="login-password"
          v-model="form.password"
          type="password"
          autocomplete="current-password"
          minlength="8"
          maxlength="72"
        />
      </AppFormField>
      <Button type="submit" :disabled="loading">{{ loading ? '登入中' : '登入' }}</Button>
    </form>
    <p class="form-footer">還沒有帳號？<RouterLink to="/register">前往註冊</RouterLink></p>
  </section>
</template>
