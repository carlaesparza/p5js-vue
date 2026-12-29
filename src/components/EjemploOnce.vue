
<script setup lang="ts">
import p5 from 'p5';
import { useP5 } from './composables/useP5';
import { onMounted } from 'vue';


const { continens } = useP5((p: p5) => {

 let simetria = 6;
 let angul = 360 / simetria;
 let colorLinia = 0

  p.setup = () => {
    p.describe(
    `Dark grey canvas that reflects the lines drawn within it in ${simetria} sections.`
  );
    p.createCanvas(800, 600)
    p.angleMode(p.DEGREES);
    p.background(50);
    p.colorMode(p.HSB, 360, 100, 100);

  }

  p.draw = () => {
    p.translate(p.width / 2, p.height / 2);
    if (p.mouseX > 0 && p.mouseX < p.width && p.mouseY > 0 && p.mouseY < p.height) {
      let comienzoX = p.mouseX - p.width / 2;
      let comienzoY = p.mouseY - p.height / 2;
      let finalX = p.pmouseX - p.width / 2;
      let finalY = p.pmouseY - p.height / 2;
      
      if (p.mouseIsPressed === true) {
        for (let i = 0; i < simetria; i++) {
          p.rotate(angul);
          p.stroke(colorLinia, 100, 100);
          p.strokeWeight(3);
          colorLinia += 1;

          if (colorLinia > 360) {
            colorLinia = 0
          }

          p.line(comienzoX, comienzoY, finalX, finalY);
          p.push();
          p.scale(1, -1);
          p.line(comienzoX, comienzoY, finalX, finalY);
          p.pop();
        }
      }
    }

  }


  p.mousePressed = () => {
    if (p.mouseX < 0 || p.mouseX > p.width || p.mouseY < 0 || p.mouseY > p.height) return;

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