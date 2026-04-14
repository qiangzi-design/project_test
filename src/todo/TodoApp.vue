<script setup lang="ts">
import { computed, ref, watch } from 'vue'

type FilterKey = 'all' | 'active' | 'completed'

interface TodoItem {
  id: number
  text: string
  completed: boolean
  createdAt: number
}

const STORAGE_KEY = 'todo-vue-vite'

const filters: Array<{ key: FilterKey; label: string }> = [
  { key: 'all', label: '全部' },
  { key: 'active', label: '进行中' },
  { key: 'completed', label: '已完成' }
]

function readTodos(): TodoItem[] {
  if (typeof window === 'undefined') return []

  try {
    const raw = window.localStorage.getItem(STORAGE_KEY)
    if (!raw) return []

    const parsed = JSON.parse(raw) as Partial<TodoItem>[]
    return parsed
      .filter((item) => typeof item.text === 'string')
      .map((item, index) => ({
        id: typeof item.id === 'number' ? item.id : Date.now() + index,
        text: item.text?.trim() ?? '',
        completed: Boolean(item.completed),
        createdAt: typeof item.createdAt === 'number' ? item.createdAt : Date.now()
      }))
      .filter((item) => item.text.length > 0)
  } catch {
    return []
  }
}

const todos = ref<TodoItem[]>(readTodos())
const draft = ref('')
const activeFilter = ref<FilterKey>('all')

watch(
  todos,
  (value) => {
    window.localStorage.setItem(STORAGE_KEY, JSON.stringify(value))
  },
  { deep: true }
)

const totalCount = computed(() => todos.value.length)
const completedCount = computed(() => todos.value.filter((todo) => todo.completed).length)
const activeCount = computed(() => totalCount.value - completedCount.value)
const completionRate = computed(() => {
  if (totalCount.value === 0) return 0
  return Math.round((completedCount.value / totalCount.value) * 100)
})

const filteredTodos = computed(() => {
  switch (activeFilter.value) {
    case 'active':
      return todos.value.filter((todo) => !todo.completed)
    case 'completed':
      return todos.value.filter((todo) => todo.completed)
    default:
      return todos.value
  }
})

function addTodo() {
  const text = draft.value.trim()
  if (!text) return

  todos.value.unshift({
    id: Date.now(),
    text,
    completed: false,
    createdAt: Date.now()
  })
  draft.value = ''
}

function handleDraftKeydown(event: KeyboardEvent) {
  if (event.key !== 'Enter' || event.isComposing) return
  addTodo()
}

function toggleTodo(id: number) {
  const todo = todos.value.find((item) => item.id === id)
  if (!todo) return
  todo.completed = !todo.completed
}

function removeTodo(id: number) {
  todos.value = todos.value.filter((todo) => todo.id !== id)
}

function clearCompleted() {
  todos.value = todos.value.filter((todo) => !todo.completed)
}

function markAllComplete() {
  const nextValue = activeCount.value > 0
  todos.value = todos.value.map((todo) => ({
    ...todo,
    completed: nextValue
  }))
}

function formatDate(timestamp: number) {
  return new Intl.DateTimeFormat('zh-CN', {
    month: 'short',
    day: 'numeric',
    hour: '2-digit',
    minute: '2-digit'
  }).format(timestamp)
}
</script>

<template>
  <main class="page-shell">
    <section class="todo-panel">
      <header class="hero">
        <div>
          <p class="eyebrow">Vue 3 + TypeScript + Vite</p>
          <h1>待办事项</h1>
          <p class="hero-copy">从一个静态单文件页面，整理为可维护、可扩展、可持久化的任务面板。</p>
        </div>
        <div class="hero-card">
          <span>完成率</span>
          <strong>{{ completionRate }}%</strong>
          <small>{{ completedCount }}/{{ totalCount }} 已完成</small>
        </div>
      </header>

      <section class="composer">
        <label class="sr-only" for="todo-input">添加待办事项</label>
        <input
          id="todo-input"
          v-model="draft"
          class="todo-input"
          type="text"
          maxlength="120"
          placeholder="输入任务内容，按 Enter 快速添加"
          @keydown="handleDraftKeydown"
        />
        <button class="primary-btn" type="button" @click="addTodo">添加任务</button>
      </section>

      <section class="toolbar">
        <div class="filters" role="tablist" aria-label="任务筛选">
          <button
            v-for="filter in filters"
            :key="filter.key"
            class="filter-chip"
            :class="{ active: activeFilter === filter.key }"
            type="button"
            @click="activeFilter = filter.key"
          >
            {{ filter.label }}
          </button>
        </div>

        <div class="toolbar-actions">
          <button class="ghost-btn" type="button" @click="markAllComplete" :disabled="totalCount === 0">
            {{ activeCount > 0 ? '全部完成' : '重置状态' }}
          </button>
          <button class="ghost-btn danger" type="button" @click="clearCompleted" :disabled="completedCount === 0">
            清理已完成
          </button>
        </div>
      </section>

      <section class="stats-grid" aria-label="任务统计">
        <article class="stat-card">
          <span>总数</span>
          <strong>{{ totalCount }}</strong>
        </article>
        <article class="stat-card">
          <span>进行中</span>
          <strong>{{ activeCount }}</strong>
        </article>
        <article class="stat-card">
          <span>已完成</span>
          <strong>{{ completedCount }}</strong>
        </article>
      </section>

      <section class="todo-list-wrapper">
        <ul v-if="filteredTodos.length > 0" class="todo-list">
          <li
            v-for="todo in filteredTodos"
            :key="todo.id"
            class="todo-item"
            :class="{ completed: todo.completed }"
          >
            <label class="todo-main">
              <input
                class="checkbox"
                type="checkbox"
                :checked="todo.completed"
                @change="toggleTodo(todo.id)"
              />
              <span class="todo-copy">
                <span class="todo-text">{{ todo.text }}</span>
                <span class="todo-meta">创建于 {{ formatDate(todo.createdAt) }}</span>
              </span>
            </label>
            <button class="delete-btn" type="button" @click="removeTodo(todo.id)">删除</button>
          </li>
        </ul>

        <div v-else class="empty-state">
          <strong>{{ totalCount === 0 ? '还没有任务' : '当前筛选下没有结果' }}</strong>
          <p>{{ totalCount === 0 ? '先添加一个任务开始。' : '切换筛选条件，或继续添加新任务。' }}</p>
        </div>
      </section>
    </section>
  </main>
</template>