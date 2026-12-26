<script setup>
import axios from 'axios'
import { computed, onMounted, ref, watch } from 'vue'

const apiUrl = import.meta.env.VITE_TODO_API_URL?.trim() || ''
const usingApi = Boolean(apiUrl)
const api = usingApi ? axios.create({ baseURL: apiUrl, timeout: 5000 }) : null
const storageKey = 'vue-todo:tasks'

function loadLocalTodos() {
  try {
    const saved = JSON.parse(localStorage.getItem(storageKey))
    if (!Array.isArray(saved)) return []

    // 兼容早期存到浏览器中的 title 和 done。
    return saved.flatMap((todo) => {
      if (!todo || !Number.isSafeInteger(todo.id)) return []
      const value = todo.value ?? todo.title
      const isCompleted = todo.isCompleted ?? todo.done
      if (typeof value !== 'string' || typeof isCompleted !== 'boolean') return []
      return [{ id: todo.id, value, isCompleted }]
    })
  } catch {
    // 本地存储不可用时，使用空列表。
  }
  return []
}

const newTodo = ref('')
const todos = ref(usingApi ? [] : loadLocalTodos())
const busy = ref(false)
const errorMessage = ref('')
let nextId = todos.value.reduce((max, todo) => Math.max(max, todo.id), 0) + 1
const remaining = computed(() => todos.value.filter((todo) => !todo.isCompleted).length)

if (!usingApi) {
  watch(todos, (tasks) => {
    try {
      localStorage.setItem(storageKey, JSON.stringify(tasks))
    } catch {
      // 浏览器不允许写入时，仍可在当前页面使用。
    }
  }, { deep: true, flush: 'sync' })
}

async function getList() {
  const { data } = await api.get('/get_list')
  todos.value = data.list
}

async function runRequest(operation) {
  if (busy.value) return
  busy.value = true
  errorMessage.value = ''
  try {
    await operation()
  } catch (error) {
    errorMessage.value = error.response?.data?.message ||
      '请求失败，请检查待办后端是否已启动。'
  } finally {
    busy.value = false
  }
}

onMounted(() => {
  if (usingApi) runRequest(getList)
})

function addTodo() {
  const value = newTodo.value.trim()
  if (!value) return
  if (!usingApi) {
    todos.value.push({ id: nextId++, value, isCompleted: false })
    newTodo.value = ''
    return
  }
  return runRequest(async () => {
    await api.post('/add_todo', { value, isCompleted: false })
    if (newTodo.value.trim() === value) newTodo.value = ''
    await getList()
  })
}

function updateTodo(todo, event) {
  const isCompleted = event.target.checked
  if (!usingApi) {
    todo.isCompleted = isCompleted
    return
  }
  // 等服务端确认后再更新界面，失败时保留原状态。
  event.target.checked = todo.isCompleted
  return runRequest(async () => {
    await api.post('/update_todo', { id: todo.id, isCompleted })
    await getList()
  })
}

function removeTodo(id) {
  if (!usingApi) {
    todos.value = todos.value.filter((todo) => todo.id !== id)
    return
  }
  return runRequest(async () => {
    await api.post('/del_todo', { id })
    await getList()
  })
}
</script>

<template>
  <main class="todo-app">
    <header class="app-header">
      <h1>Jack的待办</h1>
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
      <button class="add-button" type="submit" :disabled="busy">添加</button>
    </form>

    <p v-if="errorMessage" role="alert">{{ errorMessage }}</p>
    <ul v-if="todos.length" class="todo-list" aria-label="待办列表">
      <li
        v-for="todo in todos"
        :key="todo.id"
        class="todo-item"
        :class="{ 'is-complete': todo.isCompleted }"
      >
        <div class="todo-label">
          <input :checked="todo.isCompleted" type="checkbox" :aria-label="todo.value" :disabled="busy" @change="updateTodo(todo, $event)">
          <span class="todo-name">{{ todo.value }}</span>
        </div>
        <button
          class="delete-button"
          type="button"
          :aria-label="'删除' + todo.value"
          :disabled="busy" @click="removeTodo(todo.id)"
        >删除</button>
      </li>
    </ul>
    <p v-else-if="!busy &amp;&amp;!errorMessage" class="summary">暂无待办事项。</p>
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
