<script setup>
import CuentaAtras from './CuentaAtras.vue'
const enlaces = [
  { texto: 'Cartel', href: '#cartel' },
  { texto: 'Programación', href: '#programacion' },
  { texto: 'Entradas', href: '#entradas' },
]
</script>

<template>
  <header
    id="inicio"
    class="relative min-h-screen bg-gradient-to-br from-fuchsia-600 via-purple-700 to-indigo-900 text-white flex flex-col"
  >
    <nav class="mx-auto flex w-full max-w-6xl items-center justify-between px-4 py-5" aria-label="Menú principal">
      <a href="#inicio" class="text-lg font-extrabold tracking-wide">ONDAS<span class="text-yellow-300">DELSUR</span></a>
      <ul class="hidden gap-8 sm:flex">
        <li v-for="enlace in enlaces" :key="enlace.href">
          <a
            :href="enlace.href"
            class="font-semibold text-purple-100 hover:text-yellow-300 focus:outline-none focus:ring-2 focus:ring-yellow-300 rounded"
          >
            {{ enlace.texto }}
          </a>
        </li>
      </ul>
    </nav>

    <div class="mx-auto flex max-w-4xl flex-1 flex-col items-center justify-center px-4 text-center">
      <p class="mb-4 rounded-full bg-white/15 px-4 py-1 text-sm font-semibold uppercase tracking-widest">
        3.ª edición · Música en directo
      </p>
      <h1 class="text-5xl font-black leading-tight sm:text-6xl lg:text-8xl">
        Festival<br />Ondas del Sur
      </h1>
      <p class="mt-6 text-xl font-semibold text-yellow-300 sm:text-2xl">16, 17 y 18 de julio de 2027</p>
      <p class="mt-2 text-purple-100">Recinto Ferial · Valencia</p>
            <CuentaAtras />
      <a
        href="#entradas"
        class="mt-8 rounded-full bg-yellow-400 px-8 py-3 font-bold text-purple-900 shadow-lg hover:bg-yellow-300 focus:outline-none focus:ring-4 focus:ring-yellow-200"
      >
        Comprar entradas
      </a>
    </div>
  </header>
</template>