# Festival Ondas del Sur · TW-V1

Landing page de un festival de música ficticio, hecha con **Vue 3** y **Tailwind CSS v4** sobre **Vite**. Ejercicio TW-V1 (Tailwind + Vue, nivel fácil) de la Tarea 1 de Diseño de Interfaces Web (DIW), 2.º DAW, IES L'Estació.

## Descripción

La página presenta el festival con:
- Una **cabecera** a pantalla completa, con menú de navegación y llamada a la acción.
- Una **cuenta atrás en tiempo real** hasta el inicio del festival.
- El **cartel** de artistas.
- La **programación** por días con pestañas.
- Las **entradas**, con la opción recomendada destacada.
- Un **pie de página** con contacto y redes sociales.

Todo el diseño es responsive (móvil, tablet y escritorio) y está hecho solo con clases de utilidad de Tailwind.

## Tecnologías

- Vue 3 (Composition API con `<script setup>`)
- Tailwind CSS v4 (plugin `@tailwindcss/vite`)
- Vite
- Node.js y npm

## Instalación y ejecución

1. Clona el repositorio:
   ```bash
   git clone https://github.com/Cristian82-a/tw-v1-timoftesanchez.git
   ```
2. Entra en la carpeta:
   ```bash
   cd tw-v1-timoftesanchez
   ```
3. Instala las dependencias:
   ```bash
   npm install
   ```
4. Arranca el servidor de desarrollo:
   ```bash
   npm run dev
   ```
5. Abre en el navegador la dirección que indica la terminal (normalmente `http://localhost:5173`).

## Estructura de componentes

```
src/
├── App.vue                  → Componente raíz que une todas las secciones
├── main.js                  → Punto de entrada de la aplicación
├── style.css                → Importa Tailwind (@import "tailwindcss")
└── components/
    ├── Cabecera.vue         → Menú, título, fechas y botón de compra
    ├── CuentaAtras.vue      → Cuenta atrás (hijo de Cabecera)
    ├── Cartel.vue           → Cuadrícula de artistas
    ├── Programacion.vue     → Horarios con pestañas por día
    ├── Entradas.vue         → Tarjetas de precios
    └── PieDePagina.vue      → Contacto, redes sociales y copyright
```

| Componente | Conceptos de Vue utilizados |
|---|---|
| Cabecera | `v-for` (enlaces del menú), componente hijo |
| CuentaAtras | `ref`, `computed`, `onMounted`, `onUnmounted`, `setInterval`, `v-if` / `v-else` |
| Cartel | `v-for`, `:key`, `:src`, `v-if` |
| Programacion | `ref`, `computed`, `filter()`, `@click`, `:class` |
| Entradas | `v-for` anidado, `:class` condicional, `v-if` |
| PieDePagina | `v-for`, `:href` |

## Diseño responsive

- **Móvil:** el menú de texto se oculta, el cartel se muestra en 2 columnas y las entradas apiladas.
- **Tablet (`md:`):** el cartel pasa a 3 columnas y las entradas a 3 columnas.
- **Escritorio (`lg:`):** el cartel pasa a 4 columnas y el título crece hasta `text-8xl`.

## Uso de inteligencia artificial

En este proyecto he usado **Claude (Anthropic)** como asistente para:
- Planificar la estructura de componentes.
- Generar y revisar parte del código Vue y de las clases de Tailwind.
- Resolver errores durante la instalación.
- Redactar este README y la memoria.

He revisado, probado y entendido todo el código antes de incluirlo en el proyecto.

## Autor

**Cristian Timofte Sánchez** · critimsan@alu.edu.gva.es · [GitHub](https://github.com/Cristian82-a)

> Las imágenes son marcadores de posición de placehold.co. El festival, los artistas y los precios son ficticios.