<script setup>
import { ref } from 'vue'
import TodoList from './components/TodoList.vue'

const todos = ref([
  { id: 1, text: '完成项目需求文档', done: true },
  { id: 2, text: '设计数据库表结构', done: true },
  { id: 3, text: '编写后端 API 接口', done: false },
  { id: 4, text: '开发前端页面组件', done: false },
  { id: 5, text: '进行单元测试', done: false },
  { id: 6, text: '部署到生产环境', done: false }
])

const inputText = ref('')

let nextId = 7

function addTodo() {
  const text = inputText.value.trim()
  if (!text) return
  todos.value.push({ id: nextId++, text, done: false })
  inputText.value = ''
}
</script>

<template>
  <div class="app">
    <h1 class="title">我的待办事项</h1>

    <div class="add-bar">
      <input
        v-model="inputText"
        @keyup.enter="addTodo"
        class="add-input"
        placeholder="请输入待办事项..."
      />
      <button class="add-btn" @click="addTodo">添加</button>
    </div>

    <TodoList :todos="todos" />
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

.add-bar {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

.add-input {
  flex: 1;
  padding: 10px 14px;
  font-size: 15px;
  border: 2px solid #e5e7eb;
  border-radius: 8px;
  outline: none;
  transition: border-color 0.2s;
}

.add-input:focus {
  border-color: #3b82f6;
}

.add-btn {
  padding: 10px 20px;
  font-size: 15px;
  font-weight: 600;
  color: #ffffff;
  background-color: #3b82f6;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.add-btn:hover {
  background-color: #2563eb;
}
</style>