<script setup>
import { ref, computed } from 'vue'

const dias = ['Viernes 16', 'Sábado 17', 'Domingo 18']
const diaActivo = ref('Viernes 16')

const conciertos = [
  { id: 1, dia: 'Viernes 16', hora: '19:00', artista: 'Coral Neón', escenario: 'Escenario Sur' },
  { id: 2, dia: 'Viernes 16', hora: '21:00', artista: 'Aurora Sur', escenario: 'Escenario Principal' },
  { id: 3, dia: 'Viernes 16', hora: '23:30', artista: 'Luna Roja', escenario: 'Escenario Principal' },
  { id: 4, dia: 'Sábado 17', hora: '19:00', artista: 'Faro Azul', escenario: 'Escenario Sur' },
  { id: 5, dia: 'Sábado 17', hora: '21:00', artista: 'Kai Velas', escenario: 'Escenario Principal' },
  { id: 6, dia: 'Sábado 17', hora: '23:30', artista: 'Los Mareas', escenario: 'Escenario Principal' },
  { id: 7, dia: 'Domingo 18', hora: '20:00', artista: 'Noa Trueno', escenario: 'Escenario Sur' },
  { id: 8, dia: 'Domingo 18', hora: '23:00', artista: 'DJ Brisa', escenario: 'Escenario Principal' },
]

const conciertosDelDia = computed(() =>
  conciertos.filter((concierto) => concierto.dia === diaActivo.value)
)
</script>

<template>
  <section id="programacion" class="bg-gradient-to-b from-indigo-950 to-gray-950 px-6 py-20 text-white">
    <div class="mx-auto max-w-3xl">
      <h2 class="text-center text-4xl font-black sm:text-5xl">Programación</h2>
      <p class="mt-3 text-center text-purple-200">Elige un día para ver los horarios.</p>

      <div class="mt-10 flex flex-wrap justify-center gap-3">
        <button
          v-for="dia in dias"
          :key="dia"
          @click="diaActivo = dia"
          :class="dia === diaActivo
            ? 'bg-yellow-300 text-purple-900'
            : 'bg-white/10 text-white hover:bg-white/20'"
          class="rounded-full px-6 py-2 font-bold transition"
        >
          {{ dia }}
        </button>
      </div>

      <ul class="mt-10 space-y-4">
        <li
          v-for="concierto in conciertosDelDia"
          :key="concierto.id"
          class="flex flex-col gap-2 rounded-2xl bg-white/5 p-5 ring-1 ring-white/10 sm:flex-row sm:items-center sm:gap-6"
        >
          <span class="text-2xl font-black text-yellow-300 tabular-nums">{{ concierto.hora }}</span>
          <div class="flex-1">
            <h3 class="text-xl font-bold">{{ concierto.artista }}</h3>
            <p class="text-sm text-purple-200">{{ concierto.escenario }}</p>
          </div>
        </li>
      </ul>
    </div>
  </section>
</template>