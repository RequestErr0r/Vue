<template>
  <div class="todo-app">
    <h1>📋 Мой список задач</h1>

    <form @submit.prevent="addTask">
      <input
        v-model="newTaskText"
        type="text"
        placeholder="Что нужно сделать?"
        class="task-input"
      />
      <button type="submit" class="add-btn">Добавить</button>
    </form>

    <div class="filters">
      <button @click="hideCompleted = !hideCompleted" class="filter-btn">
        {{ hideCompleted ? 'Показать все' : 'Скрыть выполненные' }}
      </button>
    </div>

    <ul class="task-list">
      <li
        v-for="task in filteredTasks"
        :key="task.id"
        class="task-item"
      >
        <input
          type="checkbox"
          v-model="task.done"
          class="task-checkbox"
        />
        
        <span :class="{ completed: task.done }">
          {{ task.text }}
        </span>

        <button @click="removeTask(task)" class="delete-btn">✕</button>
      </li>
    </ul>

    <div class="footer">
      <span>Осталось: <strong>{{ activeTasksCount }}</strong></span>
      
      <button
        @click="clearCompleted"
        :disabled="completedCount === 0"
        class="clear-btn"
      >
        Удалить выполненные ({{ completedCount }})
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

let nextId = 4

const newTaskText = ref('')
const tasks = ref([
  { id: 1, text: 'Выучить основы Vue 3', done: true },
  { id: 2, text: 'Сделать todo-лист', done: false },
  { id: 3, text: 'Погулять с собакой', done: false }
])

const hideCompleted = ref(false)

const filteredTasks = computed(() => {
  if (!hideCompleted.value) return tasks.value
  return tasks.value.filter(task => !task.done)
})

const activeTasksCount = computed(() => {
  return tasks.value.filter(task => !task.done).length
})

const completedCount = computed(() => {
  return tasks.value.filter(task => task.done).length
})

function addTask() {
  const text = newTaskText.value.trim()
  if (text === '') return

  tasks.value.push({
    id: nextId++,
    text: text,
    done: false
  })

  newTaskText.value = ''
}

function removeTask(taskToRemove) {
  tasks.value = tasks.value.filter(task => task.id !== taskToRemove.id)
}

function clearCompleted() {
  tasks.value = tasks.value.filter(task => !task.done)
}
</script>

<style>
.todo-app {
  max-width: 600px;
  margin: 40px auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

h1 { text-align: center; color: #2c3e50; }

.task-input {
  padding: 12px;
  font-size: 16px;
  width: 70%;
  border: 2px solid #3498db;
  border-radius: 8px;
}

.add-btn {
  padding: 12px 20px;
  font-size: 16px;
  background: #3498db;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  margin-left: 8px;
}

.task-list {
  list-style: none;
  padding: 0;
  margin-top: 20px;
}

.task-item {
  display: flex;
  align-items: center;
  padding: 12px;
  background: #f8f9fa;
  margin-bottom: 8px;
  border-radius: 8px;
}

.task-item:hover {
  background: #e9ecef;
}

.task-checkbox {
  margin-right: 12px;
  transform: scale(1.3);
}

.completed {
  text-decoration: line-through;
  color: #95a5a6;
}

.delete-btn {
  margin-left: auto;
  background: #e74c3c;
  color: white;
  border: none;
  width: 32px;
  height: 32px;
  border-radius: 50%;
  cursor: pointer;
}

.filters, .footer {
  margin-top: 15px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.filter-btn, .clear-btn {
  padding: 8px 16px;
  border: 1px solid #3498db;
  background: white;
  border-radius: 6px;
  cursor: pointer;
}

.clear-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
</style>