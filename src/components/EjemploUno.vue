<script setup lang="ts">
import p5 from 'p5';
import { useP5 } from '../composables/useP5';
import { onMounted, ref } from 'vue';

const continens = ref<HTMLElement | null>(null);


const { } = useP5((p: p5) => {
    p.setup= () => {
        p.createCanvas(640, 480)
    }

    p.draw= () => {
        p.background(255,0 ,0)
        p.fill(255,0,0)
        p.noStroke()
        p.circle(320,240,50)
        p.rect(100, 100, 200, 200)
    }

    onMounted(() => {
        console.log(continens.value?.clientWidth)

        if (continens.value) {
            continens.value.style.border = '2px solid red'
        }
    })
})
</script>

<template>
    <div ref="continens"></div>
</template>


<style scoped>

</style>