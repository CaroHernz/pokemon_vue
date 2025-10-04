<template>
  <div class="home-container">
    <div class="content">
      <CarouselBS :personajes="personajes"/>
    </div>
    <!--
    <div class="content">
      <Carousel :personajes="personajes" />
    </div> 
    -->
  </div>
</template>

<script setup>
import { ref } from 'vue'
import CarouselBS from '../components/CarouselBS.vue';

const personajes = ref(
  [
    {
      "id": "25",
      "nombre": "pikachu",
    "descripcion": "Pikachu es un Pokémon de tipo eléctrico conocido por su cola en forma de rayo y sus mejillas rojas. Cuando se enfada, libera descargas eléctricas instantáneamente. Es la mascota más icónica de la franquicia Pokémon.",
      "imagen": "https://figuretopia.com/wp-content/uploads/2024/12/903-22.jpg"
    },
  {
    "id": "92",
    "nombre": "gastly",
    "descripcion": "Gastly es un Pokémon de tipo fantasma/veneno compuesto principalmente por gas. Puede envolver a sus oponentes con su cuerpo gaseoso y debilitarlos. Le gusta aparecer en edificios antiguos y asustar a las personas por diversión.",
    "imagen": "https://i.pinimg.com/736x/34/11/fd/3411fd8166db7020787c2fab7e40614b.jpg"
  },
  {
    "id": "93",
    "nombre": "haunter",
    "descripcion": "Haunter acecha en la oscuridad esperando robar la vida de cualquiera que se cruce en su camino. Su lengua está hecha de gas y un solo lametón puede dejar a su víctima temblando eternamente.",
    "imagen": "https://images3.alphacoders.com/592/592544.jpg"
  },
  {
    "id": "94",
    "nombre": "gengar",
    "descripcion": "Gengar es un Pokémon de tipo fantasma/veneno conocido como el Pokémon sombra. Se esconde en las sombras y disfruta asustando a las personas. En noches de luna llena, se dice que este Pokémon busca compañía para compartir su soledad.",
    "imagen": "https://i.pinimg.com/564x/cf/42/a8/cf42a8a3b9494ee7e01456ea39ba12b7.jpg"
  },
  {
    "id": "6",
    "nombre": "charizard",
    "descripcion": "Charizard es un Pokémon de tipo fuego/volador muy poderoso. Vuela en busca de oponentes fuertes y su aliento de fuego es capaz de derretir cualquier cosa. Prefiere luchar contra oponentes dignos de su poder.",
    "imagen": "https://i.ebayimg.com/00/s/MTA2NlgxNjAw/z/yuoAAOSwRvZjknQE/$_57.JPG?set_id=8800005007"
  },
  {
    "id": "292",
    "nombre": "shedinja",
    "descripcion": "Shedinja es un Pokémon misterioso que se forma cuando una cáscara vacía de Ninjask cobra vida. Dicen que si miras a través del agujero en su espalda, te robará el alma.",
    "imagen": "https://e1.pxfuel.com/desktop-wallpaper/526/594/desktop-wallpaper-vp-shedinja.jpg"
  },
  {
    "id": "354",
    "nombre": "banette",
    "descripcion": "Banette era originalmente una marioneta abandonada que desarrolló odio hacia el niño que lo desechó. Ahora busca venganza usando alfileres malditos para controlar a quienes lo rodean.",
    "imagen": "https://pbs.twimg.com/media/FDNJo8aX0AMP-hc.jpg"
  },
  {
    "id": "442",
    "nombre": "spiritomb",
    "descripcion": "Spiritomb está formado por 108 espíritus atrapados en una piedra por un hechizo. Fue encerrado en la Grieta Sinnoh por cometer maldades, donde permaneció durante 500 años.",
    "imagen": "https://images.squarespace-cdn.com/content/v1/5f7bd024529f9a0d5c26d7da/99c07054-e24c-419e-8797-6fb15dd71e15/GlassJellyfish%236310_Spiritomb.jpg"
  },
  {
    "id": "477",
    "nombre": "dusknoir",
    "descripcion": "Dusknoir es el guía de las almas al más allá. El sensor en su cabeza capta ondas de radio del Mundo Espiritual y su boca en el vientre puede tragarse cualquier cosa.",
    "imagen": "https://pbs.twimg.com/media/EFSFkeoXUAEPFUz?format=jpg&name=4096x4096"
  },
  {
    "id": "562",
    "nombre": "yamask",
    "descripcion": "Yamask lleva una máscara que se dice que era su rostro cuando estaba vivo. A menudo se le visto llorando mientras mira la máscara y recuerda su vida pasada.",
    "imagen": "https://cdn.weasyl.com/~susiron/submissions/44201/863833cc6c87c12b89999dfcfefa1c2f45e24cfb9e9cc712a173d7eeaa2bf5a7/susiron-yamask.png"
  },
  {
    "id": "563",
    "nombre": "cofagrigus",
    "descripcion": "Cofagrigus habita en antiguas tumbas y se disfraza de sarcófago. Atrae a los saqueadores de tumbas y los transforma en momias para agregarlos a su colección.",
    "imagen": "https://e1.pxfuel.com/desktop-wallpaper/334/428/desktop-wallpaper-pokemon-and-cofagrigus-bild-cofagrigus.jpg"
  },
  {
    "id": "609",
    "nombre": "chandelure",
    "descripcion": "Chandelure quema el espíritu de sus víctimas con llamas misteriosas. Se dice que una vez que estas llamas empiezan a arder, el alma de la víctima arderá eternamente.",
    "imagen": "https://wallpapers.com/images/hd/unique-litwick-lampent-and-chandelure-graphic-s97zb8acxyfyuv6p.jpg"
  },
  {
    "id": "678",
    "nombre": "meowstic",
    "descripcion": "Meowstic posee poderes psíquicos que usa para proteger su territorio. Cuando abre los pliegues de sus orejas, libera poderes psíquicos lo suficientemente fuertes como para tumbar un camión.",
    "imagen": "https://w0.peakpx.com/wallpaper/745/728/HD-wallpaper-pokemon-meowstic-pokemon.jpg"
  },
  {
    "id": "720",
    "nombre": "hoopa",
    "descripcion": "Hoopa puede transportar cualquier cosa a través de sus anillos dimensionales. En su forma desatada, se convierte en un ser enorme capaz de traer objetos de dimensiones alternativas.",
    "imagen": "https://wallpapercave.com/wp/wp1920442.jpg"
  },
  {
    "id": "778",
    "nombre": "mimikyu",
    "descripcion": "Mimikyu vive bajo un disfraz para parecerse a Pikachu, ya que su verdadera forma es tan terrorífica que quien la ve muere de miedo. Anhela ser amado como Pikachu.",
    "imagen": "https://i.pinimg.com/736x/f2/8c/0a/f28c0aafc948b20823d6ee97624ea430.jpg"
  },
  {
    "id": "861",
    "nombre": "grimmsnarl",
    "descripcion": "Grimmsnarl usa el pelo que cubre su cuerpo para estrangular a sus enemigos. Su cabello es más fuerte que el alambre de acero y puede controlarlo a voluntad.",
    "imagen": "https://www.korosenai.es/wp-content/uploads/2022/11/grimmsnarl.jpg"
  },
  {
    "id": "891",
    "nombre": "kubfu",
    "descripcion": "Kubfu se entrena rigurosamente para dominar el estilo de combate de golpes rápidos. Aunque pequeño, posee un espíritu indomable y una determinación inquebrantable.",
    "imagen": "https://wallpapers.com/images/hd/kubfu-with-urshifu-in-two-styles-tt44aqi2kadtmt0c.jpg"
  },
  {
    "id": "151",
    "nombre": "mew",
    "descripcion": "Mew es un Pokémon legendario de tipo psíquico considerado el ancestro de todos los Pokémon. Tiene la capacidad de volverse invisible a voluntad y puede aprender cualquier movimiento. Se dice que contiene la composición genética de todos los Pokémon.",
    "imagen": "https://images.alphacoders.com/961/thumb-1920-961007.jpg"
  }
  ]
)
</script>

<style scoped>
.home-container {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 4rem 3rem 2rem 3rem;
  min-height: 100vh;
}
.content {
  background: rgb(107, 95, 137);
  border-radius: 20px;
  padding: 0.5rem 0.5rem 2rem 0.5rem;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
  width: 80%;
}
@media (max-width: 767px) {
  .content {
    width: 100%;
    padding: 0;
  }
}
</style>