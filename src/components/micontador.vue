<script setup>
import { ref } from 'vue';
import CounterControls from './CounterControls.vue';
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
    <h1> Contador: {{ count }}</h1>
    
    <p v-if="count<0">esta negativo pendejo</p>
    <p v-if="count>0">esta positivo</p>
    <!--input para personalizar multiplicador-->
    <input v-model.number="customValue"
    type="number"
    min="1"
    placeholder="numero"
    >
    <!--componente hijo-->
    <CounterControls
      :customValue="customValue"  
      @increment="increment"     
      @decrement="decrement"
      @multiply="multiply"
      @divide="divide"
      @reset="reset"
    />
    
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