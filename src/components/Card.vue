<template>
  <div class="card">
    <div class="card-image-container">
      <img :src="imagen" :alt="nombre" class="card-img">
      <div class="pokemon-id">#{{ id.padStart(3, '0') }}</div>
    </div>
    <div class="card-body text-start">
      <h5 class="card-title text-uppercase">{{ nombre }}</h5>
      <div class="card-description">
        <p class="card-text">{{ descripcion }}</p>
      </div>
    </div>
  </div>
</template>
<script setup>
const props = defineProps({
  id: {
    type: String,
    required: true
  },
  nombre: {
    type: String,
    required: true
  },
  descripcion: {
    type: String,
    required: true
  },
  imagen: {
    type: String,
    required: true
  }
})

</script>
<style scoped>
.card {
  transition: all 0.4s ease;
  border: none;
  border-radius: 20px;
  overflow: hidden;
  background: rgb(235, 235, 235);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
  display: flex;
  flex-direction: column;
  height: 500px;
  width:100%
}

.card:hover {
  transform: scale(1.05);
  box-shadow: 0 5px 20px rgba(0, 0, 0, 0.3);
}

.card-image-container {
  position: relative;
  padding: 0;
  flex-shrink: 0;
}

.card-img {
  max-height: 300px;
  object-fit: cover;
  transition: transform 0.3s ease;
  border-radius: 12px 12px 0 0;
}

.card:hover .card-img {
  transform: scale(1.1);
}

.card-body {
  padding: 1rem;
  flex: 1;
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.pokemon-id {
  position: absolute;
  top: 10px;
  right: 15px;
  background: rgba(0, 0, 0, 0.7);
  color: white;
  padding: 4px 8px;
  border-radius: 12px;
  font-size: 0.8rem;
  font-weight: bold;
}

.card-title {
  font-weight: 700;
  color: #2c3e50;
  margin-bottom: 15px;
  font-size: 1.4rem;
}

.card-description {
  flex: 1;
  display: flex;
  flex-direction: column;
  overflow-y: auto;
}

.card-text {
  color: #6c757d;
  line-height: 1.5;
  margin-bottom: 15px;
  flex: 1
}
</style>