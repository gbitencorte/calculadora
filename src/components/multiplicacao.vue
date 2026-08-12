<script setup lang="ts">
import { ref } from 'vue'

const valorX = ref(0);
const valorY = ref(0);
const resultado = ref(0);

function multiplicar() {
    resultado.value = valorX.value * valorY.value
}

</script>

<template>
    <div class="divTudo">
        <h2>Multiplicação</h2>
        <div class="multiplicar">
            <input type="number" v-model="valorX" placeholder="Digite o número" />
            <input type="number" v-model="valorY" placeholder="Digite o número" />
            <button @click="multiplicar">Multiplicar</button>
        </div>

        <div>
            <p>Resultado é: {{ resultado }}</p>
        </div>
    </div>
</template>

<style>
.divTudo{
    display: flex;
    align-items: center;
    justify-content: center;
    flex-direction: column;
    margin-top: 40px;
}

h2{
    font-size: 35px;
    color: goldenrod;
}

button{
    background-color: gold;
    color: brown;
    border-color: gold;
    font-weight: bold;
    width: 90px;
    height: 30px;
    border-radius: 5px;
}

.multiplicar{
    display: flex;
    gap: 10px;
}
</style>