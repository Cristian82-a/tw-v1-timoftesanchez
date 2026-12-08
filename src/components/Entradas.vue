<script setup>
const entradas = [
  {
    id: 1,
    nombre: 'Entrada de día',
    precio: 45,
    recomendada: false,
    ventajas: ['Acceso un día a elegir', 'Todos los escenarios', 'Zona de comida'],
  },
  {
    id: 2,
    nombre: 'Abono 3 días',
    precio: 110,
    recomendada: true,
    ventajas: ['Acceso los 3 días', 'Todos los escenarios', 'Zona de comida', 'Pulsera conmemorativa'],
  },
  {
    id: 3,
    nombre: 'VIP',
    precio: 190,
    recomendada: false,
    ventajas: ['Acceso los 3 días', 'Zona VIP con vistas', 'Barra libre de agua', 'Entrada sin colas'],
  },
]
</script>

<template>
  <section id="entradas" class="bg-gray-950 px-6 py-20 text-white">
    <div class="mx-auto max-w-6xl">
      <h2 class="text-center text-4xl font-black sm:text-5xl">Entradas</h2>
      <p class="mt-3 text-center text-purple-200">Elige la tuya antes de que se agoten.</p>

      <div class="mt-12 grid gap-6 md:grid-cols-3 md:items-center">
        <article
          v-for="entrada in entradas"
          :key="entrada.id"
          :class="entrada.recomendada
            ? 'bg-gradient-to-br from-fuchsia-600 to-indigo-700 ring-4 ring-yellow-300 md:scale-105'
            : 'bg-gray-900 ring-1 ring-white/10'"
          class="relative flex flex-col rounded-3xl p-8"
        >
          <span
            v-if="entrada.recomendada"
            class="absolute -top-4 left-1/2 -translate-x-1/2 rounded-full bg-yellow-300 px-4 py-1 text-sm font-bold text-purple-900"
          >
            Recomendada
          </span>

          <h3 class="text-xl font-bold">{{ entrada.nombre }}</h3>
          <p class="mt-4">
            <span class="text-5xl font-black">{{ entrada.precio }} €</span>
          </p>

          <ul class="mt-6 flex-1 space-y-3">
            <li v-for="ventaja in entrada.ventajas" :key="ventaja" class="flex items-center gap-2">
              <span class="text-yellow-300">✓</span>
              <span>{{ ventaja }}</span>
            </li>
          </ul>

          <a
            href="#entradas"
            :class="entrada.recomendada
              ? 'bg-yellow-300 text-purple-900 hover:bg-yellow-200'
              : 'bg-white/10 text-white hover:bg-white/20'"
            class="mt-8 rounded-full px-6 py-3 text-center font-bold transition"
          >
            Comprar
          </a>
        </article>
      </div>
    </div>
  </section>
</template>