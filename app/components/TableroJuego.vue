<script setup>
import { onMounted, onBeforeUnmount, ref } from 'vue'
import * as THREE from 'three'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'
import { Chess } from 'chess.js'
import Background from './Background.vue'

const contenedor3D = ref(null)
const chess = new Chess()

let escena, camara, renderizador, controles
let raycaster, raton
let casillas = []
let piezas3D = new Map() // key: 'e2' → mesh
let piezaSeleccionada = null
let legalMovesHighlights = []

const tamañoCasilla = 4
const offset = 14 

onMounted(() => {
  initEscena()
  crearTablero()
  crearTodasLasPiezas()
  setupEventos()
  animar()
})

function initEscena() {
  escena = new THREE.Scene()
  escena.background = new THREE.Color(0x050508)
  escena.fog = new THREE.Fog(0x050508, 50, 150)

  camara = new THREE.PerspectiveCamera(45, window.innerWidth / window.innerHeight, 0.1, 500)
  camara.position.set(0, 40, 50)

  renderizador = new THREE.WebGLRenderer({ antialias: true })
  renderizador.setSize(900, 650)
  renderizador.shadowMap.enabled = true
  renderizador.shadowMap.type = THREE.PCFSoftShadowMap
  contenedor3D.value.appendChild(renderizador.domElement)

  // Luces
  const ambient = new THREE.AmbientLight(0xffffff, 0.4)
  escena.add(ambient)

  const spotLight = new THREE.SpotLight(0xffffff, 1000)
  spotLight.position.set(20, 50, 20)
  spotLight.castShadow = true
  spotLight.shadow.mapSize.width = 2048
  spotLight.shadow.mapSize.height = 2048
  escena.add(spotLight)
}

function crearTablero() {
  for (let fila = 0; fila < 8; fila++) {
    for (let col = 0; col < 8; col++) {
      const esClaro = (fila + col) % 2 === 0
      const material = new THREE.MeshStandardMaterial({
        color: esClaro ? 0xdee3e6 : 0x222222,
        roughness: 0.4,
        metalness: 0.2
      })

      // Usamos BoxGeometry para que el tablero tenga grosor y reciba mejor la luz
      const casilla = new THREE.Mesh(
        new THREE.BoxGeometry(tamañoCasilla, 0.5, tamañoCasilla),
        material
      )
      casilla.position.set(
        col * tamañoCasilla - offset,
        -0.25, 
        fila * tamañoCasilla - offset
      )
      casilla.receiveShadow = true
      casilla.userData = { square: getSquareName(col, fila) }
      escena.add(casilla)
      casillas.push(casilla)
    }
  }
}

function getSquareName(col, fila) {
  const files = 'abcdefgh'
  return files[col] + (8 - fila)
}

// === GENERACIÓN DE PIEZAS ESTILIZADAS ===
function crearPieza(tipo, color) {
  const group = new THREE.Group()
  const esBlanca = color === 'w'

  const material = new THREE.MeshPhysicalMaterial({
    color: esBlanca ? 0xffffff : 0x151515,
    metalness: esBlanca ? 0.3 : 0.8,
    roughness: 0.1,
    clearcoat: 1.0,
    iridescence: 0.7,
    iridescenceIOR: 1.7,
    iridescenceThicknessRange: [100, 400],
  })

  let puntos = []
  // Definición de siluetas Staunton mediante puntos (x, y)
  switch (tipo) {
    case 'p': // Peón
      puntos = [new THREE.Vector2(0,0), new THREE.Vector2(1.2,0), new THREE.Vector2(1,0.5), new THREE.Vector2(0.5,1), new THREE.Vector2(0.4,2.2), new THREE.Vector2(0.8,2.5), new THREE.Vector2(0,3)]
      break
    case 'r': // Torre
      puntos = [new THREE.Vector2(0,0), new THREE.Vector2(1.3,0), new THREE.Vector2(1.1,0.5), new THREE.Vector2(1,3.2), new THREE.Vector2(1.3,3.2), new THREE.Vector2(1.3,4)]
      break
    case 'n': // Caballo (Estilizado como pieza de ajedrez moderno)
      puntos = [new THREE.Vector2(0,0), new THREE.Vector2(1.3,0), new THREE.Vector2(1.2,0.6), new THREE.Vector2(0.6,3)]
      const head = new THREE.Mesh(new THREE.SphereGeometry(1.1, 16, 16), material)
      head.position.y = 3.2
      head.scale.set(0.8, 1.3, 1.3)
      group.add(head)
      break
    case 'b': // Alfil
      puntos = [new THREE.Vector2(0,0), new THREE.Vector2(1.2,0), new THREE.Vector2(1,0.5), new THREE.Vector2(0.4,3), new THREE.Vector2(0.7,4), new THREE.Vector2(0,4.8)]
      break
    case 'q': // Reina
      puntos = [new THREE.Vector2(0,0), new THREE.Vector2(1.4,0), new THREE.Vector2(1,1), new THREE.Vector2(0.6,4), new THREE.Vector2(1.2,5), new THREE.Vector2(0,5.5)]
      break
    case 'k': // Rey
      puntos = [new THREE.Vector2(0,0), new THREE.Vector2(1.4,0), new THREE.Vector2(1.2,1), new THREE.Vector2(0.8,4.5), new THREE.Vector2(1.4,5), new THREE.Vector2(0,6)]
      break
  }

  const geo = new THREE.LatheGeometry(puntos, 32)
  const cuerpo = new THREE.Mesh(geo, material)
  cuerpo.castShadow = true
  cuerpo.receiveShadow = true
  group.add(cuerpo)

  group.userData = { tipo, color }
  group.scale.set(0.9, 0.9, 0.9)
  return group
}

function crearTodasLasPiezas() {
  const board = chess.board()
  for (let fila = 0; fila < 8; fila++) {
    for (let col = 0; col < 8; col++) {
      const pieza = board[fila][col]
      if (!pieza) continue

      const mesh = crearPieza(pieza.type, pieza.color)
      const square = getSquareName(col, fila)
      posicionarMeshEnCasilla(mesh, square)
      
      escena.add(mesh)
      piezas3D.set(square, mesh)
    }
  }
}

function posicionarMeshEnCasilla(mesh, square) {
  const col = 'abcdefgh'.indexOf(square[0])
  const fila = 8 - parseInt(square[1])
  mesh.position.set(col * tamañoCasilla - offset, 0, fila * tamañoCasilla - offset)
}

function setupEventos() {
  raycaster = new THREE.Raycaster()
  raton = new THREE.Vector2()
  renderizador.domElement.addEventListener('click', onClick)
  controles = new OrbitControls(camara, renderizador.domElement)
  controles.enableDamping = true
}

function onClick(event) {
  const rect = contenedor3D.value.getBoundingClientRect()
  raton.x = ((event.clientX - rect.left) / rect.width) * 2 - 1
  raton.y = -((event.clientY - rect.top) / rect.height) * 2 + 1

  raycaster.setFromCamera(raton, camara)
  const intersects = raycaster.intersectObjects(casillas)

  if (intersects.length === 0) return

  const square = intersects[0].object.userData.square

  if (piezaSeleccionada) {
    intentarMover(piezaSeleccionada, square)
    piezaSeleccionada = null
    limpiarHighlights()
  } else {
    const pieza = piezas3D.get(square)
    if (pieza && pieza.userData.color === chess.turn()) {
      piezaSeleccionada = square
      mostrarMovimientosLegales(square)
    }
  }
}

function intentarMover(desde, hasta) {
  try {
    const mov = chess.move({ from: desde, to: hasta, promotion: 'q' })
    if (mov) {
      const mesh = piezas3D.get(desde)
      
      // Manejar captura visual
      if (piezas3D.has(hasta)) {
        const piezaCapturada = piezas3D.get(hasta)
        escena.remove(piezaCapturada)
      }

      piezas3D.delete(desde)
      piezas3D.set(hasta, mesh)

      // Animación de salto
      animarMovimiento(mesh, hasta)
    }
  } catch (e) { console.warn("Ilegal") }
}

function animarMovimiento(mesh, destinoSquare) {
  const col = 'abcdefgh'.indexOf(destinoSquare[0])
  const fila = 8 - parseInt(destinoSquare[1])
  const targetX = col * tamañoCasilla - offset
  const targetZ = fila * tamañoCasilla - offset
  
  const startPos = mesh.position.clone()
  let progress = 0
  
  function step() {
    progress += 0.04
    if (progress > 1) progress = 1

    mesh.position.x = THREE.MathUtils.lerp(startPos.x, targetX, progress)
    mesh.position.z = THREE.MathUtils.lerp(startPos.z, targetZ, progress)
    mesh.position.y = Math.sin(progress * Math.PI) * 5 // Efecto de arco

    if (progress < 1) requestAnimationFrame(step)
  }
  step()
}

function mostrarMovimientosLegales(square) {
  limpiarHighlights()
  chess.moves({ square, verbose: true }).forEach(m => {
    const c = casillas.find(cas => cas.userData.square === m.to)
    if (c) {
      c.material.emissive.set(0x00ff88)
      c.material.emissiveIntensity = 0.5
      legalMovesHighlights.push(c)
    }
  })
}

function limpiarHighlights() {
  legalMovesHighlights.forEach(c => c.material.emissive.set(0x000000))
  legalMovesHighlights = []
}

function animar() {
  requestAnimationFrame(animar)
  controles.update()
  renderizador.render(escena, camara)
}

onBeforeUnmount(() => {
  renderizador.dispose()
})
</script>

<template>
  <div class="escena-container">
    <div class="ui-panel">
      <h1>CHESS PRO TORNASOL</h1>   
      <p>Turno: {{ chess.turn() === 'w' ? 'Blancas' : 'Negras' }}</p>
    </div>
    <div ref="contenedor3D" class="canvas-3d"></div>
  </div>
</template>

<style scoped>
.escena-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 100vh;
  background: #050508;
  font-family: 'Segoe UI', sans-serif;
}
.ui-panel {
  text-align: center;
  color: #00ff88;
  margin-bottom: 10px;
  text-shadow: 0 0 10px rgba(0,255,136,0.4);
}
.canvas-3d {
  border: 4px solid #1a1a2e;
  border-radius: 20px;
  box-shadow: 0 0 50px rgba(0,0,0,0.8);
  overflow: hidden;
}
</style>