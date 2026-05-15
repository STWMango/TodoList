<template>
  <div id="root">
    <div class="todo-container">
      <div class="todo-wrap">
        <!-- 获取子组件中的数据 -->
        <Header
          @addTodo="addTodo"
        />
        
        <!-- 向子组件传递数据 -->
        <TodoList
          :todoList="todoList"
        />

        <!-- 在模板中传递时，vue会自动解包ref，在子组件中不需要 .value -->
        <Footer
          :todoList="todoList"
          @checkAllTodo="checkAllTodo"
          @clearDoneTodo="clearDoneTodo"
        />
      </div>
    </div>
  </div>
</template>
 
<script setup>
  import Header from './components/Header.vue';
  import Footer from './components/Footer.vue';
  import TodoList from './components/TodoList.vue';
  import { ref, provide, onMounted, watch } from 'vue';

  // 所有的任务数据
  const todoList = ref([])

  onMounted(()=>{
    // 从本地存储中获取，所有任务数据
    todoList.value = JSON.parse(localStorage.getItem('todoList')) || []
  })

  // 监听todoList，并存放到localStorage中（监听ref 深度监视）
  watch(todoList, (newTodo, oldTodo)=>{
    localStorage.setItem('todoList', JSON.stringify(newTodo))
  }, {deep:true})

  // 添加任务
  // 自定义事件，获取子组件传递的todo对象
  const addTodo = (todoObj) => {
    todoList.value.unshift(todoObj)
  }

  // 勾选或取消勾选，单个任务
  const checkTodo = (id) => {
    todoList.value.forEach((todo) => {
      if(todo.id === id) todo.done = !todo.done
    })
  }

  // 根据id删除todo
  const deleteByIdTodo = (id) => {
    todoList.value = todoList.value.filter(todo => todo.id !== id)
  }

  // 修改指定todo
  const updateTodo = (id, title) => {
    todoList.value.forEach((todo)=>{
      if(todo.id === id){
        todo.title = title
      }
    })
  }

  // 全选或取消全选
  // 自定义事件，获取footer传递的数据
  const checkAllTodo = (done) => {
    todoList.value.forEach((todo)=>{
      todo.done = done
    })
  }

  // 清除所有已完成
  const clearDoneTodo = () => {
    todoList.value = todoList.value.filter(todo => !todo.done)
  }

  // 直接给TodoItem传递函数
  // 可以多次provide，注意 key 不能重复，否则值会覆盖
  provide('checkTodo', checkTodo)
  provide('deleteByIdTodo', deleteByIdTodo)
  provide('updateTodo', updateTodo)

</script>

<style>
/*base*/
body {
  background: #fff;
}

.btn {
  display: inline-block;
  padding: 4px 12px;
  margin-bottom: 0;
  font-size: 14px;
  line-height: 20px;
  text-align: center;
  vertical-align: middle;
  cursor: pointer;
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.2), 0 1px 2px rgba(0, 0, 0, 0.05);
  border-radius: 4px;
}

.btn-danger {
  color: #fff;
  background-color: #da4f49;
  border: 1px solid #bd362f;
}

.btn-danger:hover {
  color: #fff;
  background-color: #bd362f;
}

.btn-edit {
  color: #fff;
  background-color: skyblue;
  border: 1px solid rgb(109, 168, 192);
  margin-right: 5px;
}

.btn:focus {
  outline: none;
}

.todo-container {
  width: 600px;
  margin: 0 auto;
}
.todo-container .todo-wrap {
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 5px;
}
</style>