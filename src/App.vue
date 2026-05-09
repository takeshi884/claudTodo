<template>
  <div class="app">
    <div class="container">
      <header class="header">
        <h1 class="title">
          <span class="title-icon">&#10003;</span>
          ToDoリスト
        </h1>
        <p class="subtitle">やる事をきちんと管理！！</p>
      </header>

      <div class="input-area">
        <input
          v-model="newTask"
          @keyup.enter="addTask"
          type="text"
          placeholder="新しいタスクを入力を入力してね..."
          class="task-input"
          maxlength="100"
        />
        <button @click="addTask" class="add-btn" :disabled="!newTask.trim()">
          追加
        </button>
      </div>

      <div class="stats" v-if="tasks.length > 0">
        <span class="stat">全{{ tasks.length }}件</span>
        <span class="stat done">完了{{ completedCount }}件</span>
        <span class="stat remaining">残り{{ remainingCount }}件</span>
      </div>

      <transition-group name="task-list" tag="ul" class="task-list">
        <li
          v-for="task in tasks"
          :key="task.id"
          class="task-item"
          :class="{ completed: task.done }"
        >
          <button
            @click="toggleTask(task)"
            class="check-btn"
            :class="{ checked: task.done }"
            :aria-label="task.done ? '未完了に戻す' : '完了にする'"
          >
            <svg v-if="task.done" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3">
              <polyline points="20 6 9 17 4 12" />
            </svg>
          </button>
          <span class="task-text">{{ task.text }}</span>
          <button
            @click="deleteTask(task.id)"
            class="delete-btn"
            aria-label="削除"
          >
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <line x1="18" y1="6" x2="6" y2="18" />
              <line x1="6" y1="6" x2="18" y2="18" />
            </svg>
          </button>
        </li>
      </transition-group>

      <div v-if="tasks.length === 0" class="empty-state">
        <div class="empty-icon">&#128204;</div>
        <p>タスクがありません</p>
        <p class="empty-sub">上のフォームからタスクを追加してみましょう</p>
      </div>

      <div v-if="completedCount > 0" class="clear-area">
        <button @click="clearCompleted" class="clear-btn">
          完了済みを削除 ({{ completedCount }})
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const newTask = ref('')
const tasks = ref([])
let nextId = 1

const completedCount = computed(() => tasks.value.filter(t => t.done).length)
const remainingCount = computed(() => tasks.value.filter(t => !t.done).length)

function addTask() {
  const text = newTask.value.trim()
  if (!text) return
  tasks.value.unshift({ id: nextId++, text, done: false })
  newTask.value = ''
}

function toggleTask(task) {
  task.done = !task.done
}

function deleteTask(id) {
  tasks.value = tasks.value.filter(t => t.id !== id)
}

function clearCompleted() {
  tasks.value = tasks.value.filter(t => !t.done)
}
</script>

<style>
*, *::before, *::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: 'Noto Sans JP', sans-serif;
  background: #f0f2f5;
  min-height: 100vh;
  color: #1a1a2e;
}

.app {
  min-height: 100vh;
  display: flex;
  align-items: flex-start;
  justify-content: center;
  padding: 40px 16px 80px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.container {
  width: 100%;
  max-width: 560px;
  background: #fff;
  border-radius: 24px;
  padding: 40px 32px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.15);
}

/* Header */
.header {
  text-align: center;
  margin-bottom: 32px;
}

.title {
  font-size: 2rem;
  font-weight: 600;
  color: #1a1a2e;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  letter-spacing: -0.5px;
}

.title-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  background: linear-gradient(135deg, #667eea, #764ba2);
  border-radius: 12px;
  color: #fff;
  font-size: 1.2rem;
}

.subtitle {
  margin-top: 6px;
  color: #888;
  font-size: 0.9rem;
  font-weight: 300;
}

/* Input */
.input-area {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

.task-input {
  flex: 1;
  padding: 14px 18px;
  border: 2px solid #e8e8e8;
  border-radius: 14px;
  font-size: 0.95rem;
  font-family: 'Noto Sans JP', sans-serif;
  outline: none;
  transition: border-color 0.2s, box-shadow 0.2s;
  color: #1a1a2e;
}

.task-input:focus {
  border-color: #667eea;
  box-shadow: 0 0 0 4px rgba(102, 126, 234, 0.12);
}

.task-input::placeholder {
  color: #bbb;
}

.add-btn {
  padding: 14px 24px;
  background: linear-gradient(135deg, #667eea, #764ba2);
  color: #fff;
  border: none;
  border-radius: 14px;
  font-size: 0.95rem;
  font-family: 'Noto Sans JP', sans-serif;
  font-weight: 500;
  cursor: pointer;
  transition: opacity 0.2s, transform 0.1s;
  white-space: nowrap;
}

.add-btn:hover:not(:disabled) {
  opacity: 0.9;
  transform: translateY(-1px);
}

.add-btn:active:not(:disabled) {
  transform: translateY(0);
}

.add-btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}

/* Stats */
.stats {
  display: flex;
  gap: 12px;
  margin-bottom: 16px;
  font-size: 0.82rem;
}

.stat {
  padding: 4px 10px;
  background: #f5f5f5;
  border-radius: 20px;
  color: #666;
}

.stat.done {
  background: #e8f5e9;
  color: #2e7d32;
}

.stat.remaining {
  background: #fff3e0;
  color: #e65100;
}

/* Task List */
.task-list {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.task-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 14px 16px;
  background: #fafafa;
  border: 1.5px solid #efefef;
  border-radius: 14px;
  transition: background 0.2s, border-color 0.2s, opacity 0.2s;
}

.task-item:hover {
  background: #f5f5ff;
  border-color: #d0d0f0;
}

.task-item.completed {
  opacity: 0.55;
  background: #f9f9f9;
}

/* Check Button */
.check-btn {
  flex-shrink: 0;
  width: 26px;
  height: 26px;
  border-radius: 50%;
  border: 2px solid #d0d0d0;
  background: #fff;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: border-color 0.2s, background 0.2s;
}

.check-btn svg {
  width: 14px;
  height: 14px;
  color: #fff;
}

.check-btn.checked {
  background: linear-gradient(135deg, #667eea, #764ba2);
  border-color: transparent;
}

.check-btn:hover:not(.checked) {
  border-color: #667eea;
}

/* Task Text */
.task-text {
  flex: 1;
  font-size: 0.95rem;
  line-height: 1.5;
  word-break: break-word;
  transition: text-decoration 0.2s, color 0.2s;
}

.completed .task-text {
  text-decoration: line-through;
  color: #aaa;
}

/* Delete Button */
.delete-btn {
  flex-shrink: 0;
  width: 28px;
  height: 28px;
  border: none;
  background: transparent;
  cursor: pointer;
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #ccc;
  transition: color 0.2s, background 0.2s;
}

.delete-btn svg {
  width: 16px;
  height: 16px;
}

.delete-btn:hover {
  color: #e53935;
  background: #fce4e4;
}

/* Empty State */
.empty-state {
  text-align: center;
  padding: 48px 0 32px;
  color: #bbb;
}

.empty-icon {
  font-size: 3rem;
  margin-bottom: 12px;
}

.empty-state p {
  font-size: 1rem;
  font-weight: 500;
  margin-bottom: 6px;
}

.empty-sub {
  font-size: 0.82rem !important;
  font-weight: 300 !important;
  color: #ccc !important;
}

/* Clear Button */
.clear-area {
  margin-top: 20px;
  text-align: center;
}

.clear-btn {
  padding: 8px 20px;
  border: 1.5px solid #e0e0e0;
  background: transparent;
  color: #999;
  border-radius: 20px;
  font-size: 0.82rem;
  font-family: 'Noto Sans JP', sans-serif;
  cursor: pointer;
  transition: border-color 0.2s, color 0.2s, background 0.2s;
}

.clear-btn:hover {
  border-color: #e53935;
  color: #e53935;
  background: #fce4e4;
}

/* Animations */
.task-list-enter-active,
.task-list-leave-active {
  transition: all 0.3s ease;
}

.task-list-enter-from {
  opacity: 0;
  transform: translateY(-12px);
}

.task-list-leave-to {
  opacity: 0;
  transform: translateX(20px);
}

.task-list-move {
  transition: transform 0.3s ease;
}

/* Responsive */
@media (max-width: 480px) {
  .container {
    padding: 28px 20px;
  }

  .title {
    font-size: 1.6rem;
  }

  .add-btn {
    padding: 14px 16px;
  }
}
</style>
