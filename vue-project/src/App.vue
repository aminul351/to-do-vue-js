<script setup>
import { ref } from 'vue'

const isBlue = true

const newTask = ref('')   
const tasks = ref([])  


const editIndex = ref(null)       
const editTaskValue = ref('')


const addTask = () => {
  if (newTask.value.trim() !== '') {
    tasks.value.push(newTask.value)
    newTask.value = ''
  }
}


const removeTask = (index) => {
  tasks.value.splice(index, 1)
}



const startEdit = (index) => {
  editIndex.value = index
  editTaskValue.value = tasks.value[index]
}


const updateTask = (index) => {
  if (editTaskValue.value.trim() !== '') {
    tasks.value[index] = editTaskValue.value
    editIndex.value = null
    editTaskValue.value = ''
  }
}


</script>

<template>
  <h1 class="title">Hi!</h1>
  <p id="para">hello there</p> 
  <p :class="{blue : isBlue}">hello there 11</p>
  <p class="text-4xl text-center">hello there 22</p>
  <p>hello there 33</p>
  <p>hello there 44</p>

 <p class="border-8"></p>

 <div class="p-12 text-center">
    <h1 class="font-bold pb-4 text-4xl">My To-Do List</h1>

    
    <input class="border px-4 py-2" v-model="newTask" placeholder="Add a task" />
    <button class="px-6 ml-5 py-2  rounded-4xl bg-green-200" @click="addTask">Add</button>

    
    <ul>
      <ul class="mt-6">
      <li v-for="(task, i) in tasks" :key="i" class="flex justify-center items-center gap-3 mb-3">
        
       
        <span v-if="editIndex !== i">{{ task }}</span>
        <input v-else v-model="editTaskValue" class="border px-2 py-1" />

       
        <button class="bg-red-300 px-2 py-1 rounded-4xl" @click="removeTask(i)">X</button>

        <button v-if="editIndex !== i" class="bg-yellow-300 px-2 py-1 rounded-4xl" @click="startEdit(i)">Edit</button>
        <button v-else class="bg-blue-300 px-2 py-1 rounded-4xl" @click="updateTask(i)">Save</button>
      </li>
    </ul>
    </ul>



    
  </div>

</template>

<style scoped>
#para {
  color: red;
  size: 50px;
  font-size: 40px;
  text-align: center;
  margin-top: 20px;
  font-weight: bold;
  letter-spacing: 2px;
}

.title{
  font-size: 40px;
}

.blue{
  color: blue;
}
</style>
