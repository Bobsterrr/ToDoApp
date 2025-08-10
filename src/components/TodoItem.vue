<script setup>
import {defineProps, defineEmits} from 'vue';

const props = defineProps({
  todo: {
    type: Object,
    required: true
  }
});

const emit = defineEmits(['deleteTodo']);

function deleteTodo() {
  emit('deleteTodo', props.todo.id);
}
</script>

<template>
  <li>
    <span>{{todo.text}}</span>
    <button @click='deleteTodo'>❌</button>
  </li>
</template>

<style scoped>
.todo-ited {
  display: flex;
  justify-content: space-between;
  margin: 4px 0;
}

button {
  background: red;
  color: white;
  border: none;
  cursor: pointer;
}
</style>
