<script setup>
import {ref} from 'vue';
import TodoItem from './TodoItem.vue'

const todos = ref([
  {id: 1, text: 'Learn Vue 3'},
  {id: 2, text: 'Build a Todo App'}
]);

const newTodo = ref('');

function addTodo() {
  if (newTodo.value.trim() === '') return;
  todos.value.push({
    id: Date.now(),
    text: newTodo.value
  });
  newTodo.value = '';
}

function deleteTodo(id) {
  todos.value = todos.value.filter(todo => todo.id !== id);
}
</script>

<template>
<div>
  <h2>Todo List</h2>
  <input
    v-model='newTodo'
    @keyup.enter='addTodo'
    placeHolder='Add a new todo'
  />
  <button @click='addTodo'>Add</button>

  <ul>
    <TodoItem
      v-gor='todo in todos'
      :key='todo.id'
      :todo='todo'
      @deleteTodo='deleteTodo'
    />
  </ul>
</div>
</template>

<style scoped>
input {
  padding: 5px;
  margin-right: 5px;
}
</style>
