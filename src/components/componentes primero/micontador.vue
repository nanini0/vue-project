<script setup>
import { ref } from 'vue';

const count = ref(0);

const increment = ()=> count.value++;
const decrement = ()=> count.value--;
const multiply = (value)=> count.value*=value;
const divide= (value)=> count.value/=value;
const restart = ()=>count.value=0;
const customValue = ref(2);

</script>

<template>
    <div>
    <h1>Contador: {{ count }}</h1>
    <p v-if="count<0">esta negativo pendejo</p>
    <p v-if="count>0">esta positivo</p>
    <button @click="increment">+1</button>
    <button @click="decrement">-1</button>
    <button @click="() => multiply(customValue)">*</button>
    <button @click="() => divide(customValue)">/</button>
    <input 
          v-model.number="customValue" 
          type="number" 
          placeholder="Número"
          min="1"
        >
    <button @click="() => restart(0)">restart</button>
  </div>
</template>



<style scoped>
.buttons {
  display: flex;
  gap: 0.5rem;
  margin-top: 1rem;
}

button {
  padding: 0.5rem 1rem;
  cursor: pointer;
}
</style>