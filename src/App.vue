<template>
  <v-app>
    <router-view />
  </v-app>
</template>

<script lang="ts" setup>
  import { computed, onMounted, onUnmounted } from 'vue'
  import { useTheme } from 'vuetify/framework'
  import { useCounterStore } from '@/stores/useCounter.ts'

  const counterStore = useCounterStore()

  let intervalId: number | undefined

  function handleOnline () {
    counterStore.processQueue()
  }

  const theme = useTheme()

  function initTheme () {
    try {
      const saved = localStorage.getItem('theme')
      if (saved === 'light' || saved === 'dark') {
        theme.change(saved)
      }
    } catch {
      // localStorage nicht verfügbar
    }
  }

  onMounted(() => {
    counterStore.processQueue()
    window.addEventListener('online', handleOnline)
    initTheme()

    intervalId = window.setInterval(() => {
      counterStore.processQueue()
    }, 30_000)
  })

  onUnmounted(() => {
    window.removeEventListener('online', handleOnline)
    clearInterval(intervalId)
  })
</script>
