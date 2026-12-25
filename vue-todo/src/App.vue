<script setup>
import { computed, ref, watch } from 'vue'

const storageKey = 'vue-todo:tasks'

function loadTodos() {
  try {
    const saved = localStorage.getItem(storageKey)
    if (saved === null) return []

    const tasks = JSON.parse(saved)
    if (Array.isArray(tasks) && tasks.every((todo) =>
      todo && Number.isSafeInteger(todo.id) &&
      typeof todo.title === 'string' && typeof todo.done === 'boolean',
    )) {
      return tasks
    }
  } catch {
    // 存储不可用或数据损坏时，仍然可以在当前页面使用待办列表。
  }
  return []
}

const newTodo = ref('')
const todos = ref(loadTodos())
let nextId = todos.value.reduce((max, todo) => Math.max(max, todo.id), 0) + 1

// 深度监听也能捕获单条待办的 done 变化。
watch(todos, (tasks) => {
  try {
    localStorage.setItem(storageKey, JSON.stringify(tasks))
  } catch {
    // 浏览器禁止存储或空间不足时，保留页面里的操作。
  }
}, { deep: true, flush: 'sync' })
const remaining = computed(() => todos.value.filter((todo) => !todo.done).length)

function addTodo() {
  const title = newTodo.value.trim()
  if (!title) return

  todos.value.push({ id: nextId++, title, done: false })
  newTodo.value = ''
}

function removeTodo(id) {
  todos.value = todos.value.filter((todo) => todo.id !== id)
}
</script>

<template>
  <main class="todo-app">
    <header class="app-header">
      <h1>我的待办</h1>
      <p class="summary" aria-live="polite">还有 {{ remaining }} 项未完成</p>
    </header>

    <form class="todo-entry" @submit.prevent="addTodo">
      <input
        v-model="newTodo"
        class="todo-input"
        type="text"
        aria-label="新待办"
        placeholder="输入一项新待办"
      >
      <button class="add-button" type="submit">添加</button>
    </form>

    <ul v-if="todos.length" class="todo-list" aria-label="待办列表">
      <li
        v-for="todo in todos"
        :key="todo.id"
        class="todo-item"
        :class="{ 'is-complete': todo.done }"
      >
        <div class="todo-label">
          <input v-model="todo.done" type="checkbox" :aria-label="todo.title">
          <span class="todo-name">{{ todo.title }}</span>
        </div>
        <button
          class="delete-button"
          type="button"
          :aria-label="'删除' + todo.title"
          @click="removeTodo(todo.id)"
        >删除</button>
      </li>
    </ul>
    <p v-else class="summary">暂无待办事项。</p>
  </main>
</template>

<style>
* { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      padding: clamp(28px, 10vh, 96px) 16px;
      font: 16px/1.5 system-ui, "Microsoft YaHei", sans-serif;
      color: #1d2942;
      background: linear-gradient(145deg, #e8e3ff, #e0efff);
    }
</style>

<style scoped>
.todo-app {
      max-width: 600px;
      margin: 0 auto;
      padding: clamp(20px, 5vw, 40px);
      border: 1px solid #fff;
      border-radius: 24px;
      background: #fff;
      box-shadow: 0 18px 48px #2d3c6f1a;
    }

    .app-header { margin-bottom: 24px; }
    h1 { margin: 0; font-size: clamp(26px, 5vw, 34px); }
    .summary { margin: 4px 0 0; color: #58647c; font-size: 14px; }

    .todo-entry { display: flex; gap: 8px; }
    input, button { font: inherit; }
    .todo-input {
      flex: 1;
      min-width: 0;
      padding: 11px 14px;
      border: 1px solid #cbd2e5;
      border-radius: 10px;
    }
    :focus-visible { outline: 2px solid #4337c9; outline-offset: 3px; }

    .add-button {
      flex-shrink: 0;
      border: 0;
      border-radius: 10px;
      padding: 10px 17px;
      color: white;
      background: #4939c7;
      cursor: pointer;
    }

    .todo-list {
      display: grid;
      gap: 9px;
      margin: 24px 0 0;
      padding: 0;
      list-style: none;
    }
    .todo-item {
      display: flex;
      align-items: center;
      gap: 12px;
      padding: 9px 12px;
      border: 1px solid #e5e9f5;
      border-radius: 12px;
      background: #f8f9fd;
    }

    .todo-label {
      display: flex;
      flex: 1;
      align-items: center;
      gap: 10px;
      min-width: 0;
      overflow-wrap: anywhere;
    }
    .todo-label input {
      width: 18px;
      height: 18px;
      flex: 0 0 18px;
      margin: 0;
      accent-color: #4939c7;
    }
    .is-complete .todo-name { color: #596580; text-decoration: line-through; }

    .delete-button {
      flex-shrink: 0;
      padding: 7px 9px;
      border: 0;
      border-radius: 7px;
      color: #a92948;
      background: transparent;
      font-size: 14px;
      cursor: pointer;
    }
    .add-button:hover { background: #3c2eac; }
    .delete-button:hover { background: #fceaf0; }
</style>
