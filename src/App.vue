<script setup>
import { ref, watchEffect } from 'vue'
import AddForm from './components/AddForm.vue'
import TodoList from './components/TodoList.vue'

const startTodos = [
  { id: 1, title: 'Помыть руки',     completed: true  },
  { id: 2, title: 'Сделать зарядку', completed: false },
  { id: 3, title: 'Наконец изучить Vue', completed: true }
]

const saved = localStorage.getItem('todos')
const todos = ref(
  saved ? JSON.parse(saved) : startTodos
)

watchEffect(() => {
  localStorage.setItem('todos', JSON.stringify(todos.value))
})

function addTodo(title) {
  const newTodo = {
    id: Date.now(),
    title,
    completed: false
  }
  todos.value.push(newTodo)
}

function deleteTodoByid(id) {
  todos.value = todos.value.filter(todo => todo.id !== id)
}

function changeTodos(id) {
  const todo = todos.value.find(t => t.id === id)
  if (todo) {
    todo.completed = !todo.completed
  }
}
</script>

<template>
  <div>
    <h1>Todo Vue</h1>
    
    <AddForm :add-todo="addTodo" />
    
    <TodoList
      :todos="todos"
      :delete-todo-byid="deleteTodoByid"
      :change-todos="changeTodos"
    />
  </div>
</template>

<style>

</style>