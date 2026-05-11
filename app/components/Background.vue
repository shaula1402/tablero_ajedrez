<script setup>
import { onMounted, onBeforeUnmount, ref } from 'vue'
import * as THREE from 'three'

const bgContainer = ref(null)
let scene, camera, renderer, particles = []

onMounted(() => {
  // Configuración básica
  scene = new THREE.Scene()
  camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000)
  camera.position.z = 50

  renderer = new THREE.WebGLRenderer({ alpha: true, antialias: true })
  renderer.setSize(window.innerWidth, window.innerHeight)
  renderer.setClearColor(0x000000, 0) // Fondo transparente
  bgContainer.value.appendChild(renderer.domElement)

  // Crear elementos flotantes (inspirados en ajedrez)
  const geometryCube = new THREE.BoxGeometry(1, 1, 1)
  const geometryOcta = new THREE.OctahedronGeometry(1, 0)
  
  const material = new THREE.MeshBasicMaterial({ 
    color: 0x00ff88, 
    wireframe: true, 
    transparent: true, 
    opacity: 0.15 
  })

  for (let i = 0; i < 60; i++) {
    const isCube = Math.random() > 0.5
    const mesh = new THREE.Mesh(isCube ? geometryCube : geometryOcta, material)
    
    // Posición aleatoria
    mesh.position.set(
      (Math.random() - 0.5) * 100,
      (Math.random() - 0.5) * 100,
      (Math.random() - 0.5) * 100
    )
    
    // Rotación aleatoria
    mesh.rotation.set(Math.random() * Math.PI, Math.random() * Math.PI, 0)
    
    // Velocidad personalizada
    mesh.userData = {
      speedX: (Math.random() - 0.5) * 0.02,
      speedY: (Math.random() - 0.5) * 0.02,
      rotSpeed: Math.random() * 0.01
    }

    scene.add(mesh)
    particles.push(mesh)
  }

  const animate = () => {
    requestAnimationFrame(animate)
    
    particles.forEach(p => {
      p.position.x += p.userData.speedX
      p.position.y += p.userData.speedY
      p.rotation.x += p.userData.rotSpeed
      p.rotation.y += p.userData.rotSpeed

      // Reposicionar si salen de la pantalla (loop infinito)
      if (Math.abs(p.position.x) > 60) p.position.x *= -0.9
      if (Math.abs(p.position.y) > 60) p.position.y *= -0.9
    })

    renderer.render(scene, camera)
  }

  window.addEventListener('resize', onResize)
  animate()
})

const onResize = () => {
  camera.aspect = window.innerWidth / window.innerHeight
  camera.updateProjectionMatrix()
  renderer.setSize(window.innerWidth, window.innerHeight)
}

onBeforeUnmount(() => {
  window.removeEventListener('resize', onResize)
  renderer.dispose()
})
</script>

<template>
  <div ref="bgContainer" class="background-canvas"></div>
</template>

<style scoped>
.background-canvas {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  z-index: -1; /* Detrás de todo */
  background: radial-gradient(circle at center, #0a0a1a 0%, #050508 100%);
  pointer-events: none;
}
</style>