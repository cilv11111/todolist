<script setup>
const todos = [
  { id: 1, text: '完成项目需求文档', done: true },
  { id: 2, text: '设计数据库表结构', done: true },
  { id: 3, text: '编写后端 API 接口', done: false },
  { id: 4, text: '开发前端页面组件', done: false },
  { id: 5, text: '进行单元测试', done: false },
  { id: 6, text: '部署到生产环境', done: false }
]
</script>

<template>
  <div class="app">
    <h1 class="title">我的待办事项</h1>
    <ul class="todo-list">
      <li v-for="todo in todos" :key="todo.id" class="todo-item">
        <span class="checkbox" :class="{ checked: todo.done }">
          {{ todo.done ? '✓' : '' }}
        </span>
        <span class="todo-text" :class="{ done: todo.done }">
          {{ todo.text }}
        </span>
      </li>
    </ul>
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

.todo-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.todo-item {
  display: flex;
  align-items: center;
  padding: 14px 16px;
  border-radius: 8px;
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