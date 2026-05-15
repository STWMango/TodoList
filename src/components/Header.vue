<template>
  <div class="todo-header">
    <input type="text" placeholder="请输入你的任务名称，按回车键确认" v-model="title" @keydown.enter="add"/>
  </div>
</template>
 
<script setup>
  // nanoid用于生成id
  import {nanoid} from 'nanoid';
  import { ref } from 'vue';

  // 获取输入框中的title
  const title = ref('')

  // 要触发父组件中 自定义事件
  const emit = defineEmits(['addTodo'])

  // 添加todo
  const add = () => {
    // 数据校验
    if(!title.value.trim()) return alert('任务不能为空！')

    // 生成一个todo对象
    const todoObj = {id:nanoid(), title:title.value, done:false}
    // 向app父组件传递todo对象
    // 触发父组件自定义事件
    emit('addTodo', todoObj)

    // 添加完成后，清空输入框
    title.value = ''
  }

</script>

<style scoped>
/*header*/
.todo-header input {
  width: 560px;
  height: 28px;
  font-size: 14px;
  border: 1px solid #ccc;
  border-radius: 4px;
  padding: 4px 7px;
}

.todo-header input:focus {
  outline: none;
  border-color: rgba(82, 168, 236, 0.8);
  box-shadow: inset 0 1px 1px rgba(0, 0, 0, 0.075), 0 0 8px rgba(82, 168, 236, 0.6);
}
</style>