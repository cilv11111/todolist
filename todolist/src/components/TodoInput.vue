<script setup>
import { ref } from 'vue'

const emit = defineEmits(['add'])

const inputText = ref('')

function submit() {
  const text = inputText.value.trim()
  if (!text) return
  emit('add', text)
  inputText.value = ''
}
</script>

<template>
  <div class="add-bar">
    <input
      v-model="inputText"
      @keyup.enter="submit"
      class="add-input"
      placeholder="请输入待办事项..."
    />
    <button class="add-btn" @click="submit">添加</button>
  </div>
</template>

<style scoped>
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