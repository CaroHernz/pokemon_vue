<div align=center>

<img src="public/pikachu.png" alt= "Pokémon - Vue" width="90" height="90">

# Pokémon con Vue.js
Aplicación web desarrollada con Vue.js que muestra una colección de Pokémon con temática de Halloween mediante un carrusel interactivo. Este proyecto fue desarrollado como parte del Módulo 7 - ABP1 sobre Componentes y su ciclo de vida en Vue.

<img src="https://img.shields.io/badge/Vue.js-3.x-4FC08D?logo=vuedotjs" > 
<img src="https://img.shields.io/badge/Bootstrap-5.x-7952B3?logo=bootstrap" > 
<img src="https://img.shields.io/badge/Vite-4.x-646CFF?logo=vite" >

</div>

## 🚀 Características
* Carrusel interactivo con navegación entre Pokémon
* Cards informativas de cada Pokémon
* Diseño responsive utilizando Bootstrap
* Temática Halloween con Pokémon fantasma y oscuros
* Interfaz moderna con efectos hover y transiciones suaves

## Requerimientos
- Utilizar Vue y sus directivas
- Crear una estructura Vue y sus componentes
- Usar un arreglo que recorra (nombre, descripción)
- Crear mínimo 2 componentes y pasar datos por medio de props
- Los datos deben estar definidos en un objeto "data" dentro del componente y en el "template" mostrar datos dinámicamente

### ✅ Requerimientos Cumplidos

#### ✔️ Utilizar Vue y sus directivas
- `v-for` para recorrer el array de Pokémon
- `v-bind` o `:` para binding de propiedades
- `v-on` o `@` para manejo de eventos
- `v-if`/`v-else` para renderizado condicional

#### ✔️ Usar arreglo que recorra (nombre, descripción)

````
const personajes = ref([
  {
    "id": "94",
    "nombre": "gengar",
    "descripcion": "Gengar es el Pokémon sombra definitivo...",
    "imagen": "https://..."
  },
  // ... más Pokémon
])
````

#### ✔️ Crear mínimo 2 componentes y pasar datos por props

* **Card.vue:** Recibe `id`, `nombre`, `descripcion`, `imagen`
* **CarouselBS.vue:** Recibe `personajes` (array completo)

#### ✔️ Datos en objeto "data" y template dinámico

* Datos definidos en `ref()` (Composition API)
* Template muestra datos dinámicamente con `{{ }}`

## 📦 Instalación y Ejecución

````
# Instalar dependencias
npm install

# Servidor de desarrollo
npm run dev

# Build para producción
npm run build

# Preview build de producción
npm run preview
````

## 📂 Estructura del proyecto

````
src/
├── router/
│   └── index.js          # Configuración del router
├── views/
│   └── Home.vue          # Página de inicio
├── components/           # Componentes reutilizables
│   ├── Card.vue       
│   ├── CarouselBS.vue       
│   ├── Footer.vue       
│   └── Navbar.vue        
├── App.vue
├── main.js
└── style.css

````
## 🛠️ Tecnologías Utilizadas
- **Vue 3** - Framework principal
- **Vue Router** - Navegación SPA
- **Bootstrap 5** - Estilos y componentes UI
- **Vite** - Tooling de desarrollo
- **Composition API** - `<script setup>`

## 🔧 Funcionalidades Implementadas
1. **Carrusel Responsive:** Navegación fluida entre Pokémon
2. **Diseño Temático:** Colores y estilo acorde a Halloween
3. **Efectos Visuales:** Transiciones y hover effects
4. **Scroll Interno:** Descripciones largas con scroll
5. **Responsive Design:** Adaptable a dispositivos móviles y contenedores flexibles, con imágenes optimizadas

#### Creado por:
<div align= center>
  <a href="https://github.com/CaroHernz">Carolina Hernández</a>

**⭐ ¡Si te gusta este proyecto, dale una estrella en GitHub!**

</div>
