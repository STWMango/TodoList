<template>
  <li>
    <label>
      <!--这里勾选和取消勾选可以使用change和click作为事件处理-->
      <input type="checkbox" :checked="todo.done" @change="handleCheck(todo.id)"/>
      <!--v-model数据的双向绑定，checkbox使用v-model来双向绑定其是否被勾选,也可以实现效果但不推荐(因为其实修改了props中的数据)-->
      <!--这里修改了从List修改过来的props,这里的不允许改是浅层次，就是如果props是一个对象则这个修改这个对象的某一个属性vue是放行的-->
      <!-- <input type="checkbox" v-model="todo.done"/>-->
      <span v-show="!todo.isEdit">{{ todo.title }}</span>
      <input
        type="text"
        v-show="todo.isEdit"
        :value="todo.title"
        @blur="handleBlur(todo,$event)"
        ref="inputTitle"
      />
    </label>
    <button class="btn btn-danger" @click="handleDelete(todo.id)">删除</button>
    <button class="btn btn-edit" v-show="!todo.isEdit" @click="handleEdit(todo)">编辑</button>
  </li>
</template>
 
<script setup>
  import { inject, ref, nextTick } from 'vue';

  // 获取TodoList中传过来的todo
  const props = defineProps({
    todo: Object,
  })

  // 获取app根组件传递的函数（可以多次接收）
  const checkTodo = inject('checkTodo')
  const deleteByIdTodo = inject('deleteByIdTodo')
  const updateTodo = inject('updateTodo')

  // 勾选或取消勾选
  const handleCheck = (id) => {
    checkTodo(id)
  }

  // 根据id删除todo
  const handleDelete = (id) => {
    if(confirm('确认删除吗？')){
      deleteByIdTodo(id)
    }
  }

  // 通过ref获取修改文本框
  const inputTitle = ref(null)

  // 编辑指定todo
  const handleEdit = (todo)=>{
    // 为todo添加属性，修改状态
    todo.isEdit = true
    // 使用nextTick钩子，点击编辑按钮，自动获取焦点
    nextTick(()=>{
      inputTitle.value.focus()
    })
  }

  // 失去焦点，真正执行修改
  const handleBlur = (todo, e)=>{
    // 退出编辑状态
    todo.isEdit = false
    // 数据校验
    if(!e.target.value.trim()) return alert('任务不能为空！')
    // 执行app组件传递过来的函数，修改todo
    updateTodo(todo.id, e.target.value)
  }

</script>

<style scoped>
/*item*/
li {
  list-style: none;
  height: 36px;
  line-height: 36px;
  padding: 0 5px;
  border-bottom: 1px solid #ddd;
}

li label {
  float: left;
  cursor: pointer;
}

li label li input {
  vertical-align: middle;
  margin-right: 6px;
  position: relative;
  top: -1px;
}

li button {
  float: right;
  display: none;
  margin-top: 3px;
}

li:before {
  content: initial;
}

li:last-child {
  border-bottom: none;
}

li:hover{
  background: #ddd;
}

li:hover button{
  display: block;
}
</style>