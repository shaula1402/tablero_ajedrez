<template>
  <div class="app-wrapper">
    <!-- El fondo siempre presente detrás -->
    <Background />

    <!-- Tu juego de ajedrez encima -->
    <main class="game-container">
      <TableroJuego />
    </main>
  </div>
</template>

<script setup>
import Background from './components/Background.vue'
import TableroJuego from './components/TableroJuego.vue'
</script>

<style>
/* Reset básico para que el fondo ocupe todo */
body, html {
  margin: 0;
  padding: 0;
  overflow: hidden; /* Evita scrolls innecesarios */
  background-color: #050508; /* Color base por si el canvas tarda en cargar */
}

.app-wrapper {
  position: relative;
  width: 100vw;
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
}

.game-container {
  z-index: 1; /* Asegura que esté por encima del fondo */
  pointer-events: none; /* Permite que el ratón "atraviese" el contenedor si es necesario */
}

/* IMPORTANTE: El tablero SÍ debe recibir eventos */
.game-container > * {
  pointer-events: auto;
}
</style>