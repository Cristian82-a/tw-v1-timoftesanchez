<script setup>
const artistas = [
  { id: 1, nombre: 'Luna Roja', genero: 'Pop', dia: 'Viernes 16', cabeza: true, imagen: 'https://placehold.co/400x400/a21caf/ffffff?text=Luna+Roja' },
  { id: 2, nombre: 'Los Mareas', genero: 'Rock', dia: 'Sábado 17', cabeza: true, imagen: 'https://placehold.co/400x400/7e22ce/ffffff?text=Los+Mareas' },
  { id: 3, nombre: 'DJ Brisa', genero: 'Electrónica', dia: 'Domingo 18', cabeza: true, imagen: 'https://placehold.co/400x400/4338ca/ffffff?text=DJ+Brisa' },
  { id: 4, nombre: 'Aurora Sur', genero: 'Indie', dia: 'Viernes 16', cabeza: false, imagen: 'https://placehold.co/400x400/c026d3/ffffff?text=Aurora+Sur' },
  { id: 5, nombre: 'Kai Velas', genero: 'Reggae', dia: 'Sábado 17', cabeza: false, imagen: 'https://placehold.co/400x400/9333ea/ffffff?text=Kai+Velas' },
  { id: 6, nombre: 'Noa Trueno', genero: 'Hip hop', dia: 'Domingo 18', cabeza: false, imagen: 'https://placehold.co/400x400/6d28d9/ffffff?text=Noa+Trueno' },
  { id: 7, nombre: 'Coral Neón', genero: 'Electropop', dia: 'Viernes 16', cabeza: false, imagen: 'https://placehold.co/400x400/db2777/ffffff?text=Coral+Neon' },
  { id: 8, nombre: 'Faro Azul', genero: 'Folk', dia: 'Sábado 17', cabeza: false, imagen: 'https://placehold.co/400x400/4f46e5/ffffff?text=Faro+Azul' },
]
</script>

<template>
  <section id="cartel" class="bg-gray-950 px-6 py-20 text-white">
    <div class="mx-auto max-w-6xl">
      <h2 class="text-center text-4xl font-black sm:text-5xl">Cartel</h2>
      <p class="mt-3 text-center text-purple-200">Tres días, ocho artistas y un solo escenario.</p>

      <div class="mt-12 grid grid-cols-2 gap-4 md:grid-cols-3 lg:grid-cols-4">
        <article
          v-for="artista in artistas"
          :key="artista.id"
          class="group relative overflow-hidden rounded-2xl bg-gray-900 ring-1 ring-white/10 transition hover:-translate-y-1 hover:ring-fuchsia-500"
        >
          <img :src="artista.imagen" :alt="'Foto de ' + artista.nombre" class="aspect-square w-full object-cover" />
          <span
            v-if="artista.cabeza"
            class="absolute left-3 top-3 rounded-full bg-yellow-300 px-3 py-1 text-xs font-bold text-purple-900"
          >
            Cabeza de cartel
          </span>
          <div class="p-4">
            <h3 class="text-lg font-bold">{{ artista.nombre }}</h3>
            <p class="text-sm text-purple-200">{{ artista.genero }} · {{ artista.dia }}</p>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>