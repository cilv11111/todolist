<script setup>
import TodoItem from './TodoItem.vue'

defineProps({
  todos: {
    type: Array,
    required: true
  }
})
<<<<<<< HEAD
=======

const emit = defineEmits(['toggle'])
>>>>>>> feature/项目组件化
</script>

<template>
  <ul class="todo-list">
    <TodoItem
      v-for="todo in todos"
      :key="todo.id"
      :todo="todo"
<<<<<<< HEAD
=======
      @toggle="emit('toggle', $event)"
>>>>>>> feature/项目组件化
    />
  </ul>
</template>

<style scoped>
.todo-list {
  list-style: none;
  padding: 0;
  margin: 0;
}
</style>