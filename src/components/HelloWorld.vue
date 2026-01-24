<template>
  <v-sheet class="mx-auto" max-width="300">
    <v-form validate-on="submit lazy" @submit.prevent="submit">
      <v-text-field
        v-model="userName"
        :rules="userNameRules"
        label="User name"
      ></v-text-field>

      <v-text-field
        v-model="password"
        :rules="passwordRules"
        label="Password"
        type="password"
      ></v-text-field>

      <v-btn
        :loading="loading"
        class="mt-2"
        text="Submit"
        type="submit"
        block
      ></v-btn>
    </v-form>
  </v-sheet>
</template>

<script setup>
import { ref } from 'vue'

const userNameRules = [value => checkApi(value)]
const passwordRules = [
  value => !!value || 'Password is required.',
  value => (value && value.length >= 8) || 'Password must be at least 8 characters.',
  value => /[A-Z]/.test(value) || 'Password must contain at least one uppercase letter.',
  value => /[a-z]/.test(value) || 'Password must contain at least one lowercase letter.',
  value => /[0-9]/.test(value) || 'Password must contain at least one number.',
]

const loading = ref(false)
const userName = ref('')
const password = ref('')

async function submit(event) {
  loading.value = true
  const results = await event
  loading.value = false
  alert(JSON.stringify(results, null, 2))
}

let timeout = -1
async function checkApi(userName) {
  return new Promise(resolve => {
    clearTimeout(timeout)
    timeout = setTimeout(() => {
      if (!userName) return resolve('Please enter a user name.')
      if (userName === 'johnleider') return resolve('User name already taken. Please try another one.')
      return resolve(true)
    }, 1000)
  })
}
</script>