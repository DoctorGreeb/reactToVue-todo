<script setup>

const props = defineProps({
  addTodo: {
    type: Function,
    required: true
  }
})

function handleKeyUp(e) {
  if (e.key === 'Enter' && e.target.value.trim()) {
    props.addTodo(e.target.value.trim())
    e.target.value = ''
  }
}
</script>

<template>
  <div class="input_elem">
    <input 
      placeholder="Новая задача"
      type="text"
      @keyup="handleKeyUp"
      autofocus
    />
  </div>
</template>