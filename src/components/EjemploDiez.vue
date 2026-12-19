
<script setup lang="ts">
import p5 from 'p5';
import { useP5 } from './composables/useP5';
import { onMounted } from 'vue';


const { continens } = useP5((p: p5) => {

    const listaParaules = ['Con', 'este', 'vaivén', 'finaliza', 'el', 'curso', 'de', 'Apps', 'y', 'arte', 'multimedia']

    let verbum = 0
    
    let locationH = 0

    let incrementum = 5



  p.setup = () => {
    p.createCanvas(800, 600)
    

  }

  p.draw = () => {
    p.background(120)
    p.noStroke()

    let palabra = listaParaules[verbum % listaParaules.length]

    locationH += incrementum

    if (incrementum > 0 && locationH + p.textWidth(palabra) >= 800) {
        verbum++
        incrementum *= -1

        palabra = listaParaules[verbum % listaParaules.length]
        locationH = 800 - p.textWidth(palabra)
    }

    if (incrementum < 0 && locationH <= 0) {
        verbum++
        incrementum *= -1
        locationH = 0
    }
    p.fill(255)
    p.textSize(70)
    p.text(palabra, locationH, 300)
    

    
    }


  p.mousePressed = () => {
    if (p.mouseX < 0 || p.mouseX > p.width || p.mouseY < 0 || p.mouseY > p.height) return;

    verbum++
    incrementum *= -1
  }

});

onMounted(() => {
  if (continens.value) {
    continens.value.style.boxShadow = '2px 2px 10px rgba(0, 0, 0, 0.15)'
  }
})

</script>

<template>
  <div class="flex justify-center mt-6">
    <div class="w-fit" ref="continens"></div>
  </div>

</template>


<style scoped>

</style>