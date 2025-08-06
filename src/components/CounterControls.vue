
<script setup>

// difinimos los eventos que emitira este componente al componente padre
const emit = defineEmits(['increment','decrement','multiply','divide','restart'])


//aqui definiremos el props (datos que recibe el padre)

const props = defineProps({
    customValue:{
        type: Number,
        default:2 //valor por defecto que tendra el customValue 
    }
});
</script>

<template>
<div>
    <button @click="emit('increment')">+1</button>
    <button @click="emit('decrement')">-1</button>
    <button @click="emit('multiply', props.customValue)">x{{ props.customValue }}</button>
    <button @click="emit('divide', props.customValue)">/{{ props.customValue }}</button>
    <button @click="emit('reset')">Reiniciar</button> 
</div>
</template>



<style scoped>
.controls {
  display: flex;
  gap: 10px;
  margin-top: 20px;
}
button {
  padding: 8px 12px;
  background-color: #42b983;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}
</style>