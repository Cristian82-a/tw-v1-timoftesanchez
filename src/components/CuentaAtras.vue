<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'

const fechaFestival = new Date('2027-07-16T18:00:00')
const ahora = ref(Date.now())
let intervalo = null

const restante = computed(() => Math.max(fechaFestival.getTime() - ahora.value, 0))

const unidades = computed(() => {
  const totalSegundos = Math.floor(restante.value / 1000)
  return [
    { nombre: 'Días', valor: Math.floor(totalSegundos / 86400) },
    { nombre: 'Horas', valor: Math.floor((totalSegundos % 86400) / 3600) },
    { nombre: 'Minutos', valor: Math.floor((totalSegundos % 3600) / 60) },
    { nombre: 'Segundos', valor: totalSegundos % 60 },
  ]
})

onMounted(() => {
  intervalo = setInterval(() => {
    ahora.value = Date.now()
  }, 1000)
})

onUnmounted(() => {
  clearInterval(intervalo)
})
</script>

<template>
  <div class="mt-8 w-full max-w-2xl" aria-live="polite">
    <p v-if="restante === 0" class="text-2xl font-bold text-yellow-300">¡El festival ya ha empezado!</p>
    <div v-else class="grid grid-cols-2 gap-3 sm:grid-cols-4 sm:gap-4">
      <div
        v-for="unidad in unidades"
        :key="unidad.nombre"
        class="rounded-2xl bg-white/10 px-4 py-4 backdrop-blur-sm ring-1 ring-white/20"
      >
        <span class="block text-4xl font-black tabular-nums sm:text-5xl">
          {{ String(unidad.valor).padStart(2, '0') }}
        </span>
        <span class="text-xs font-semibold uppercase tracking-widest text-purple-100">{{ unidad.nombre }}</span>
      </div>
    </div>
  </div>
</template>