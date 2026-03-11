<template>
<div class="app">

<Header />

<div class="layout">

<FormularioConta
@calcular="calculate"
/>

<ResultadoConta
:total="total"
:tipValue="tipValue"
:perPerson="perPerson"
:message="message"
/>

</div>

</div>
</template>

<script setup>
import { ref } from 'vue'

import Header from './components/Header.vue'
import FormularioConta from './components/FormularioConta.vue'
import ResultadoConta from './components/ResultadoConta.vue'

const total = ref(0)
const tipValue = ref(0)
const perPerson = ref(0)
const message = ref('')

function calculate(data){

const billValue = Number(data.bill)
const tipPercent = Number(data.tip)
const peopleCount = Number(data.people)

if(!billValue || !tipPercent || !peopleCount){
alert('Preencha os dados')
message.value='Algo deu errado.'
return
}

tipValue.value=(billValue*tipPercent)/100
total.value=billValue+tipValue.value
perPerson.value=total.value/peopleCount
message.value='Ok'

}
</script>