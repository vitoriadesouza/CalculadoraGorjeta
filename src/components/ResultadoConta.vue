<template>

<div class="panel">

<h2>Resultado</h2>

<div class="result">Total: R$ {{ total }}</div>
<div class="result">Gorjeta: R$ {{ tipValue }}</div>
<div class="result">Por pessoa: R$ {{ perPerson }}</div>
<div class="result message">{{ message }}</div>

</div>

</template>

<script setup>

defineProps({
total:Number,
tipValue:Number,
perPerson:Number,
message:String
})

</script>

<style scoped>

.result{
margin-bottom:6px;
font-size:14px;
}

.message{
font-weight:bold;
margin-top:10px;
}

</style>