<template>
  <footer class="bg-dark text-light text-center py-3 mt-5">
    <div class="container">
      <div class="row align-items-center">
        <div class="col-6 text-start name">
      © 2025 Carolina Hernández Barra
        </div>
        <div class="col-6 text-end redes">
          <a href="https://github.com/CaroHernz" target="_blank">
            <i class="fa-brands fa-github fa-xl me-2"></i>
          </a>
          <a href="https://www.linkedin.com/in/carolinahernandezbarra/" target="_blank">
            <i class="fa-brands fa-linkedin fa-xl"></i>
          </a>
        </div>
      </div>
    </div>
    
  </footer>
</template>
<style scoped>
.name {
  color: slategray;
  font-size: 14px;
}
.redes a i{
  color: slategray;
  transition: all 0.3s ease-in-out
}
.redes a:hover i {
  color: rgb(142, 111, 223);
  transform: scale(1.1);
}
</style>