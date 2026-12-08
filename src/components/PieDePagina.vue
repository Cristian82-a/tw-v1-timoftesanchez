<script setup>
const redes = [
  { nombre: 'Instagram', url: 'https://www.instagram.com' },
  { nombre: 'TikTok', url: 'https://www.tiktok.com' },
  { nombre: 'X', url: 'https://x.com' },
  { nombre: 'YouTube', url: 'https://www.youtube.com' },
]

const anio = new Date().getFullYear()
</script>

<template>
  <footer class="border-t border-white/10 bg-black px-6 py-12 text-white">
    <div class="mx-auto flex max-w-6xl flex-col items-center gap-8 text-center md:flex-row md:justify-between md:text-left">
      <div>
        <a href="#inicio" class="text-2xl font-black tracking-tight">
          ONDAS<span class="text-yellow-300">DELSUR</span>
        </a>
        <p class="mt-2 text-sm text-gray-400">16, 17 y 18 de julio de 2027 · Recinto Ferial · Valencia</p>
        <p class="mt-1 text-sm text-gray-400">
          Contacto:
          <a href="mailto:critimsan@alu.edu.gva.es" class="text-purple-300 hover:text-yellow-300">critimsan@alu.edu.gva.es</a>
        </p>
      </div>

      <ul class="flex flex-wrap justify-center gap-3">
        <li v-for="red in redes" :key="red.nombre">
          <a
            :href="red.url"
            target="_blank"
            rel="noopener noreferrer"
            class="block rounded-full bg-white/10 px-5 py-2 text-sm font-semibold transition hover:bg-fuchsia-600"
          >
            {{ red.nombre }}
          </a>
        </li>
      </ul>
    </div>

    <p class="mt-10 text-center text-xs text-gray-500">
      © {{ anio }} Festival Ondas del Sur · Proyecto académico de Cristian Timofte Sánchez
    </p>
  </footer>
</template>