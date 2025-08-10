<template>
  <div class="todo-list">
    <div v-if="todos.length === 0" class="empty-state">
      Задач еще нет!
    </div>
    <div v-else class="todos-container">
      <Todo
        v-for="todo in todos"
        :key="todo.id"
        :todo="todo"
        @toggle="$emit('toggle-todo', $event)"
        @delete="$emit('delete-todo', $event)"
      />
    </div>
    <div class="todo-stats" v-if="todos.length > 0">
      <span class="stats-text">
        {{ completedCount }} of {{ todos.length }} completed
      </span>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'
import Todo from './Todo.vue'

const props = defineProps({
  todos: {
    type: Array,
    required: true
  }
})

const emit = defineEmits(['toggle-todo', 'delete-todo'])

const completedCount = computed(() => {
  return props.todos.filter(todo => todo.completed).length
})
</script>

<style scoped>
.todo-list {
  min-height: 200px;
}

.empty-state {
  text-align: center;
  color: #666;
  font-style: italic;
  padding: 40px 20px;
}

.todos-container {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.todo-stats {
  margin-top: 20px;
  text-align: center;
  padding-top: 15px;
  border-top: 1px solid #eee;
}

.stats-text {
  color: #666;
  font-size: 14px;
}
</style>
