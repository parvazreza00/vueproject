<script setup>
import { ref, provide,reactive,watch } from 'vue'

const newTaskText = ref("");

const tasks = ref(JSON.parse(localStorage.getItem("tasks") || "[]"));

const statusOption = ["initial", "in-progress","about end",'completed'];

const addTask = () =>{
  if(!newTaskText.value.trim()) return;

  tasks.value.push({
    id: Date.new(),
    text: newTaskText.value,
    status: "initial",
  });

  newTaskText.value = ""
}

</script>

<template>
  <div class="container">
    <h1>Vue 3 To-Do List App</h1>

    <!-- add task area -->
     <div>
      <input type="text" v-model="newTaskText" placeholder="Enter new task...">
      <button @click="addTask">Add Task</button>
     </div>
   

  </div>
  
</template>