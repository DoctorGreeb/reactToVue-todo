<script setup lang="ts">

defineProps({
  id:       Number,
  title:    String,
  completed: Boolean,
  deleteTodoByid: Function,
  changeTodos:    Function
})
</script>

<template>
  <div 
    class="todo_card"
:style="{
  background: completed
    ? 'linear-gradient(125deg, #e0f7fa 0%, #b2f2ea 40%, #80deea 100%)'
    : 'linear-gradient(125deg, #263238 10%, #37474f 50%, #455a64 100%)',
  color: completed ? '#004d40' : '#cfd8dc',
  boxShadow: completed
    ? '0 12px 40px rgba(176, 242, 234, 0.42), inset 0 4px 16px rgba(255,255,255,0.45)'
    : '0 12px 40px rgba(0,0,0,0.55), inset 0 2px 10px rgba(0,0,0,0.4)',
  border: completed
    ? '1px solid rgba(176, 242, 234, 0.35)'
    : '1px solid rgba(144, 164, 174, 0.35)'
}"
    @click="changeTodos?.(id)"
    @dblclick="deleteTodoByid?.(id)"
  >
    <h2>{{ title }}</h2>
  </div>
</template>