<template>
  <div class="max-w-2xl mx-auto mt-10 bg-white p-8 rounded-xl shadow-lg">
    <h1 class="text-4xl text-center font-bold uppercase text-gray-800 mb-8">
      Task Management App
    </h1>

    <form class="space-y-5">
      <!-- Task Title -->
      <div>
        <label
          for="task-title"
          class="block text-sm font-medium text-gray-700 mb-2"
        >
          Task Title
        </label>
        <input
          id="task-title"
          type="text"
          placeholder="Enter task title"
          class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
        />
      </div>

      <!-- Priority -->
      <div>
        <label
          for="priority"
          class="block text-sm font-medium text-gray-700 mb-2"
        >
          Task Priority
        </label>
        <select
          id="priority"
          class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
        >
          <option>Choose Priority</option>
          <option>High</option>
          <option>Medium</option>
          <option>Low</option>
        </select>
      </div>

      <!-- Button -->
      <button
        type="submit"
        class="w-full py-3 bg-blue-500 text-white font-semibold rounded-lg hover:bg-blue-600 transition duration-300"
      >
        Add Task
      </button>
    </form>

    <!-- Task Header -->
    <div class="flex justify-between items-center mt-10 border-t pt-5">
      <p class="font-semibold text-gray-700">
        All Tasks Listed Below:
      </p>

      <button
        class="px-4 py-2 bg-green-500 text-white rounded-lg hover:bg-green-600 transition"
      >
        Create Task
      </button>
    </div>
  </div>
</template>

<script setup>
</script>

<style scoped>
body {
  background-color: #f3f4f6;
}
</style>