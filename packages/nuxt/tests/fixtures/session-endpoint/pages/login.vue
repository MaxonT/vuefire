<script setup>
import { signInAnonymously, signOut } from 'firebase/auth'

defineOptions({ name: 'SessionLogin' })

const auth = useFirebaseAuth()
const user = useCurrentUser()
const isServer = import.meta.server
const ready = ref(false)
onMounted(() => {
  ready.value = true
})
</script>

<template>
  <div data-uid>{{ user?.uid ?? (isServer ? 'broken' : 'anon') }}</div>
  <button v-if="ready" @click="signInAnonymously(auth)">Sign in</button>
  <button v-if="ready" @click="signOut(auth)">Sign out</button>
</template>
