<template>
  <div class="bootstrap-carousel">
    <div id="pokemonCarousel" class="carousel slide" data-bs-ride="carousel">
      <div class="carousel-indicators">
        <button 
          v-for="(personaje, index) in personajes" 
          :key="personaje.id"
          type="button" 
          data-bs-target="#pokemonCarousel" 
          :data-bs-slide-to="index"
          :class="{ active: index === 0 }"
          :aria-label="'Slide ' + (index + 1)"
        ></button>
      </div>

      <div class="carousel-inner">
        <div 
          v-for="(personaje, index) in personajes" 
          :key="personaje.id"
          class="carousel-item"
          :class="{ active: index === 0 }"
        >
          <div class="d-flex justify-content-center">
            <div class="pokemon-card-wrapper">
              <Card 
                :id="personaje.id"
                :nombre="personaje.nombre"
                :descripcion="personaje.descripcion"
                :imagen="personaje.imagen"
              />
            </div>
          </div>
        </div>
      </div>

      <button class="carousel-control-prev" type="button" data-bs-target="#pokemonCarousel" data-bs-slide="prev">
        <span class="carousel-control-prev-icon" aria-hidden="true"></span>
        <span class="visually-hidden">Anterior</span>
      </button>
      <button class="carousel-control-next" type="button" data-bs-target="#pokemonCarousel" data-bs-slide="next">
        <span class="carousel-control-next-icon" aria-hidden="true"></span>
        <span class="visually-hidden">Siguiente</span>
      </button>
    </div>
  </div>
</template>

<script setup>
import Card from './Card.vue'

const props = defineProps({
  personajes: {
    type: Array,
    required: true,
    default: () => []
  }
})

</script>

<style scoped>
.bootstrap-carousel {
  width: 100%;
}
.pokemon-card-wrapper {
  max-width: 600px;
  width: 95%;
  margin: 0 ;
}
.carousel-inner {
  height: 565px;
  display: flex;
  align-items: top;
  padding: 1rem 0;
}
.carousel-item {
    transition: transform 0.6s ease-in-out;
}

.carousel-control-prev,
.carousel-control-next {
  width: 50px;
  height: 50px;
  background:slategray;
  border-radius: 50%;
  top: 50%;
  transform: translateY(-50%);
  margin: 0 20px;
}

.carousel-control-prev:hover,
.carousel-control-next:hover {
  background: #492d6b;
}

.carousel-indicators {
  bottom: -10px;
}
@media (max-width: 767px) {
  .carousel-inner {
    height: 580px;
  }
  .carousel-indicators {
    bottom: 0;
  }
  .carousel-indicators button {
    width: 2px;
    height: 2px;
    
  }
}


.carousel-indicators button {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  margin: 0 5px;
  background-color: #dee2e6;
  border: none;
}

.carousel-indicators button.active {
  background-color: #492d6b;
}
</style>