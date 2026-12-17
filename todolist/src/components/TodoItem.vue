<script setup>
defineProps({
  todo: {
    type: Object,
    required: true
  }
})
<<<<<<< HEAD
</script>

<template>
  <li class="todo-item">
=======

const emit = defineEmits(['toggle'])
</script>

<template>
  <li class="todo-item" @click="emit('toggle', todo.id)">
>>>>>>> feature/项目组件化
    <span class="checkbox" :class="{ checked: todo.done }">
      {{ todo.done ? '✓' : '' }}
    </span>
    <span class="todo-text" :class="{ done: todo.done }">
      {{ todo.text }}
    </span>
  </li>
</template>

<style scoped>
.todo-item {
  display: flex;
  align-items: center;
  padding: 14px 16px;
  border-radius: 8px;
<<<<<<< HEAD
=======
  cursor: pointer;
>>>>>>> feature/项目组件化
  transition: background-color 0.2s;
}

.todo-item:hover {
  background-color: #f9fafb;
}

.checkbox {
  width: 22px;
  height: 22px;
  border: 2px solid #d1d5db;
  border-radius: 6px;
  margin-right: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 14px;
  font-weight: bold;
  flex-shrink: 0;
  transition: all 0.2s;
}

.checkbox.checked {
  background-color: #10b981;
  border-color: #10b981;
  color: #ffffff;
}

.todo-text {
  font-size: 15px;
  color: #374151;
}

.todo-text.done {
  text-decoration: line-through;
  color: #9ca3af;
}
</style>