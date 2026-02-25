<script setup>
import TodoItem from './TodoItem.vue'

defineProps({
  todos: Array,
  deleteTodoByid: Function,
  changeTodos:    Function
})
</script>

<template>
  <div>
    <TodoItem
      v-for="todo in todos"
      :key="todo.id"
      v-bind="todo"
      :delete-todo-byid="deleteTodoByid"
      :change-todos="changeTodos"
    />
  </div>
</template>