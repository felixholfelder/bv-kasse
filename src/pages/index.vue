<template>
  <v-container class="fill-height d-flex flex-column justify-center" max-width="1100">
    <div>
      <v-app-bar title="Kassensystem BV Altenstadt">
        <template #append>
          <v-btn
            :aria-label="isDark ? 'Helles Theme' : 'Dunkles Theme'"
            color="surface-variant"
            :icon="isDark ? 'mdi-weather-sunny' : 'mdi-weather-night'"
            @click="toggleTheme"
          />

          <v-btn color="surface-variant" icon="mdi-cog" @click="$router.push('/admin/login')" />
        </template>
      </v-app-bar>

      <v-row>
        <v-col
          v-for="item in items"
          :key="item.id"
          cols="12"
          md="4"
          sm="12"
        >
          <v-card
            class="py-4"
            color="surface-variant"
            rounded="lg"
            :title="item.name"
            variant="tonal"
            @click="$router.push({ name: 'eventRegister', params: { eventRegisterId: item.id } })"
          />
        </v-col>

        <p v-if="showError">{{ errorMessage }}</p>
      </v-row>
    </div>
  </v-container>
</template>

<script setup lang="ts">
  import type { Event } from '@/types/event.ts'
  import type { EventRegister } from '@/types/event_register.ts'
  import { computed, onMounted, ref } from 'vue'
  import { useTheme } from 'vuetify'
  import { useFirestore } from '@/composable/useFirestore.ts'

  const { getActiveEventRegistersByEventId, getCurrentActiveEvent } = useFirestore()
  const items = ref<EventRegister[]>()
  const showError = ref(false)
  const errorMessage = ref('')

  const theme = useTheme()
  const isDark = computed(() => theme.global.current.value.dark)

  function toggleTheme () {
    const next = isDark.value ? 'light' : 'dark'
    theme.change(next)
    localStorage.setItem('theme', next)
  }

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

  onMounted(async () => {
    showError.value = false
    errorMessage.value = ''

    initTheme()

    try {
      const currentActiveEvent: Event = await getCurrentActiveEvent()
      items.value = await getActiveEventRegistersByEventId(currentActiveEvent.id)
    } catch (error: any) {
      showError.value = true
      errorMessage.value = error.message
    }
  })
</script>
