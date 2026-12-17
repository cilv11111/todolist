<script setup>
import { ref } from 'vue'
import TodoInput from './components/TodoInput.vue'
import TodoList from './components/TodoList.vue'

const todos = ref([
  { id: 1, text: '完成项目需求文档', done: true },
  { id: 2, text: '设计数据库表结构', done: true },
  { id: 3, text: '编写后端 API 接口', done: false },
  { id: 4, text: '开发前端页面组件', done: false },
  { id: 5, text: '进行单元测试', done: false },
  { id: 6, text: '部署到生产环境', done: false }
])

let nextId = 7

function addTodo(text) {
  todos.value.push({ id: nextId++, text, done: false })
}

function toggleTodo(id) {
  const todo = todos.value.find(t => t.id === id)
  if (todo) todo.done = !todo.done
}
</script>

<template>
  <div class="app">
    <h1 class="title">我的待办事项</h1>
    <TodoInput @add="addTodo" />
    <TodoList :todos="todos" @toggle="toggleTodo" />
  </div>
</template>

<style scoped>
.app {
  max-width: 520px;
  margin: 60px auto;
  padding: 32px;
  background: #ffffff;
  border-radius: 12px;
  box-shadow: 0 4px 24px rgba(0, 0, 0, 0.08);
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
}

.title {
  margin: 0 0 24px;
  font-size: 24px;
  font-weight: 600;
  color: #1f2937;
  text-align: center;
}
</style>