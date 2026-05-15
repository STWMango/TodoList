<template>
  <ul class="todo-main">
    <!-- 遍历todoList数组，todo为每个事的对象  向子组件传递todo对象 -->
    <TodoItem
      v-for="todo in todoList"
      :key="todo.id"
      :todo="todo"
    />
  </ul>
</template>
 
<script setup>
  import TodoItem from './TodoItem.vue';

  // 获取app父组件传递的数据
  const props = defineProps({
    todoList: Object,
  })


</script>

<style scoped>
/*main*/
.todo-main {
  margin-left: 0;
  border: 1px solid #ddd;
  border-radius: 2px;
  padding: 0px;
}

.todo-empty {
  height: 40px;
  line-height: 40px;
  border: 1px solid #ddd;
  border-radius: 2px;
  padding-left: 5px;
  margin-top: 10px;
}
</style>