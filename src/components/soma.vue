<script setup lang="ts">
import { ref } from 'vue'

const valorX = ref(0);
const valorY = ref(0);
const resultado = ref(0);

function somar() {
    resultado.value = valorX.value + valorY.value
}

</script>

<template>
    <div class="divTudo">
        <h2>Soma</h2>
        <div class="somar">
            <input type="number" v-model="valorX" placeholder="Digite o número" />
            <input type="number" v-model="valorY" placeholder="Digite o número" />
            <button @click="somar">Somar</button>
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
    width: 60px;
    height: 30px;
    border-radius: 5px;
}

.somar{
    display: flex;
    gap: 10px;
}

p{
    color: brown;
    font-size: 20px;
}
</style>