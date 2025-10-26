<template>
  <div>
    <h1>Список заданий</h1>

    

    <div class="tasks">
      <TaskItem 
        v-for="task in tasks" 
        :key="task._id"  
        :task="task"
       >
        
      </TaskItem>
    </div>

  </div>
</template>


<script setup lang="ts">
import { ref, computed } from "vue";
import TaskItem from "./components/TaskItem.vue";

const tasks = [
  { _id: "1", title: "Утреник", text: "Приготовить поесть" },
  { _id: "2", title: "Почилить", text: "Пройтись погулять" },
  { _id: "3", title: "Сделать дз", text: "Выполнить ДЗ" },
  { _id: "4", title: "Уженик", text: "Приготовить ужин" },
];



</script>

<style>
.tasks {
  display: flex;
  gap: 16px;
  flex-direction: column;
}
</style>
