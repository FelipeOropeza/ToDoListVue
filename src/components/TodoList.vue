<script lang="ts" setup>
import { ref } from "vue";
import type { Todo } from "../types";

const newTask = ref<string>("");
const tasks = ref<Todo[]>([]);

function addTask() {
  if (!newTask.value.trim()) return;

  tasks.value.push({
    id: Date.now(),
    text: newTask.value,
    completed: false,
  });

  newTask.value = "";
}

function removeTask(id: number) {
  tasks.value = tasks.value.filter((t) => t.id !== id);
}
</script>

<template>
  <div class="max-w-md mx-auto mt-10 bg-white shadow-xl rounded-2xl p-8">
    <h1 class="text-3xl font-bold text-center mb-6 text-gray-800">
      ✨ To-Do List
    </h1>

    <!-- Input -->
    <div class="flex gap-3 mb-5">
      <input
        v-model="newTask"
        @keyup.enter="addTask"
        placeholder="Nova tarefa..."
        class="flex-1 px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-indigo-400 focus:outline-none"
      />
      <button
        @click="addTask"
        class="px-4 py-2 bg-indigo-600 text-white rounded-lg font-semibold hover:bg-indigo-700 transition"
      >
        Adicionar
      </button>
    </div>

    <!-- Lista -->
    <ul class="space-y-3">
      <li
        v-for="task in tasks"
        :key="task.id"
        class="flex items-center justify-between bg-gray-50 px-4 py-3 rounded-xl shadow-sm hover:bg-indigo-50 transition"
        :class="{ 'opacity-60': task.completed }"
      >
        <label class="flex items-center gap-3">
          <input
            type="checkbox"
            v-model="task.completed"
            class="w-5 h-5 accent-indigo-600"
          />
          <span
            :class="{
              'line-through text-gray-500': task.completed,
              'text-gray-800': !task.completed
            }"
            class="text-lg"
          >
            {{ task.text }}
          </span>
        </label>

        <button
          @click="removeTask(task.id)"
          class="text-red-500 hover:text-red-700 text-xl transition"
        >
          ✖
        </button>
      </li>
    </ul>
  </div>
</template>
