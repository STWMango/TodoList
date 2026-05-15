<template>
  <!--隐式类型转换-->
  <div class="todo-footer" v-show="total" >
    <label>
      <!--这里也可用v-model来替代，此时不需要计算属性了-->
      <!--<input type="checkbox" :checked="isAll" @change="checkAll"/>-->
      <input type="checkbox" v-model="isAll"/>
    </label>
    <span>
       <span>已完成 {{ doneTotal }}</span> / 全部 {{ total }}
    </span>
    <button class="btn btn-danger" @click="clearDone">清除已完成任务</button>
  </div>
</template>
 
<script setup>
  import { computed } from 'vue';

  // 获取app中的todoList（解构赋值）
  // 在模板中传递时，vue会自动解包ref，在子组件中不需要 .value
  const { todoList } = defineProps({
    todoList: Object,
  })

  // 通过计算属性，统计数据  通常使用const定义
  // 统计全部
  const total = computed(()=>{
    return todoList.length
  })

  // 统计已完成
  const doneTotal = computed(()=>{
    // pre：计数器，起始值为0
    return todoList.reduce((pre, todo)=> pre + (todo.done ? 1 : 0) ,0)
  })

  // 要触发父组件中 自定义事件（可以一次定义多个）
  const emit = defineEmits(['checkAllTodo', 'clearDoneTodo'])

  // 全选按钮
  const isAll = computed({
    get(){
      return doneTotal === total && total > 0
    },
    set(value){
      // 触发app组件中自定义事件
      emit('checkAllTodo', value)
    }
  })

  // 清除已完成任务按钮
  const clearDone = ()=>{
    if(confirm('确认删除已完成吗？')){
      // 触发app父组件，自定义事件
      emit('clearDoneTodo')
    }
  }

</script>

<style scoped>
/*footer*/
.todo-footer {
  height: 40px;
  line-height: 40px;
  padding-left: 6px;
  margin-top: 5px;
}

.todo-footer label {
  display: inline-block;
  margin-right: 20px;
  cursor: pointer;
}

.todo-footer label input {
  position: relative;
  top: -1px;
  vertical-align: middle;
  margin-right: 5px;
}

.todo-footer button {
  float: right;
  margin-top: 5px;
}
</style>