
<script setup lang="ts">
import p5 from 'p5'
import { useP5 } from './composables/useP5'
import { onMounted } from 'vue'

const { continens } = useP5((p: p5) => {
    const listaParaules = [
        'Con', 'este', 'vaivén', 'finaliza',
        'el', 'curso', 'de', 'Apps', 'y',
        'arte', 'multimedia'
    ]

    let verbum = 0
    let locationH = 0
    let incrementum = 6
    let final = false

    p.setup = () => {
        p.createCanvas(800, 600)
        p.background(120)
    
    }

    
    p.draw = () => {
        p.background(120)
        p.fill(255)
        p.noStroke()
        p.textFont('Arial')

        // Mensaje final girando en el centro
        if (final) {
            p.push()
            p.translate(400, 300)
            p.rotate(p.frameCount * 0.03)

            p.textSize(60)
            p.textAlign(p.LEFT, p.BASELINE)

            const mensaje = 'HASTA PRONTO'
            const ancho = p.textWidth(mensaje)

            p.text(mensaje, -ancho / 2, 20)

            p.pop()
            return
        }

        // Movimiento de las palabras
        p.textSize(80)
        p.textAlign(p.LEFT, p.BASELINE)

        const palabra = listaParaules[verbum]
        const ancho = p.textWidth(palabra)

        const nuevaPosicion = locationH + incrementum

        const derecha = incrementum > 0 &&
            nuevaPosicion + ancho >= p.width

        const izquierda = incrementum < 0 &&
            nuevaPosicion <= 0

        if (derecha || izquierda) {
            locationH = derecha ? p.width - ancho : 0

            // Si multimedia llega al extremo, activar el mensaje final
            if (verbum === listaParaules.length - 1) {
                final = true
                return
            }

            // Cambiar a la siguiente palabra y dirección
            incrementum *= -1
            verbum++

            const anchoNuevo = p.textWidth(listaParaules[verbum])

            locationH = derecha
                ? p.width - anchoNuevo
                : 0

        } else {
            locationH = nuevaPosicion
        }

        p.text(listaParaules[verbum], locationH, 300)
    }

    p.mousePressed = () => {
        if (final) return

        
        if (
            p.mouseX < 0 || p.mouseX > p.width ||
            p.mouseY < 0 || p.mouseY > p.height
        ) return

        if (verbum === listaParaules.length - 1) {
            final = true
            return
        }

        verbum++

        incrementum *= -1

        p.textSize(80)
        const ancho = p.textWidth(listaParaules[verbum])

        locationH = incrementum > 0
            ? 0
            : p.width - ancho
    }

})

onMounted(() => {
    if (continens.value) {
        continens.value.style.boxShadow =
            '2px 2px 10px rgba(0, 0, 0, 0.15)'
    }
})
</script>

<template>
    <div class="flex justify-center mt-6">
        <div class="w-fit" ref="continens"></div>
    </div>
</template>

<style scoped></style>
