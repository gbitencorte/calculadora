<script setup lang="ts">
import {ref} from 'vue';
import Soma from './components/soma.vue'
import Subtracao from './components/subtracao.vue';
import Multiplicacao from './components/multiplicacao.vue';
import Divisao from './components/divisao.vue';

let showSoma = ref(false);
let showSub = ref(false);
let showMult = ref(false);
let showDiv = ref(false);

//Quando clicar em SOMA, todas as outras operações serão escondidas
//e somente a SOMA irá aparecer
function soma(){
  showSoma.value = true;
  showDiv.value = false;
  showMult.value = false;
  showSub.value = false;
}
function sub(){
  showSoma.value = false;
  showDiv.value = false;
  showMult.value = false;
  showSub.value = true;
}
function div(){
  showSoma.value = false;
  showDiv.value = true;
  showMult.value = false;
  showSub.value = false;
}
function mult(){
  showSoma.value = false;
  showDiv.value = false;
  showMult.value = true;
  showSub.value = false;
}


</script>

<template>
  <div class="corFundo">

    <div class="titulo">
      <h1>Calculadora</h1>
      <p>
        Execute as quatro operações matemáticas
      </p>
    </div>
    
    <div>
      <h2>Escolha a operação:</h2>
      <div class="btn-oper">
        <button @click="soma" >+</button>
        <button @click="sub">-</button>
        <button @click="mult">*</button>
        <button @click="div">/</button>
      </div>
    </div>

    <Soma v-if="showSoma"/>
    <Subtracao v-if="showSub"/>
    <Multiplicacao v-if="showMult"/>
    <Divisao v-if="showDiv"/>
  </div>
</template>

<style>
html, body {
  margin: 0;
  padding: 0;
  height: 100%;
}
</style>

<style scoped>
.corFundo{
  background-color: lemonchiffon;
  min-height: 100vh;
  width: 100%;
  box-sizing: border-box;
  padding: 20px;     
}

h1{
  color: goldenrod;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 60px;
  font-style: oblique;
  padding: 0;
  margin: 0;
}

p{
  color: goldenrod;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 25px;
  padding: 0;
  margin: 0;
}

h2{
  color: goldenrod;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 28px;
}

.btn-oper{
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
}

button{
  background-color: gold;
  border-color: gold;
  color: brown;
  font-weight: bold;
  width: 40px;
  height: 40px;
  font-size: 15px;
}

.titulo{
  display: flex;
  align-items: center;
  justify-content: center;
  flex-direction: column;
  gap: 10px;
  margin-top: 70px;
  margin-bottom: 40px;
}
</style>
