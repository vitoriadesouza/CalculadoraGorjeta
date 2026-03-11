<template>

<div class="panel">

<h2>Entradas</h2>

<input v-model="bill" class="input" placeholder="Valor da conta" />
<input v-model="tip" class="input" placeholder="Porcentagem da gorjeta" />
<input v-model="people" class="input" placeholder="Número de pessoas" />

<button class="small-btn" @click="enviar">
Calcular
</button>

</div>

</template>

<script setup>
import { ref } from 'vue'

const emit = defineEmits(['calcular'])

const bill = ref('')
const tip = ref('')
const people = ref('')

function enviar(){

emit('calcular',{
bill:bill.value,
tip:tip.value,
people:people.value
})

}
</script>

<style scoped>

h2{
margin-bottom:10px;
font-size:18px;
}

button{
width:100%;
margin-top:8px;
}

</style>