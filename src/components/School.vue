//School.vue
<template>
    <!-- 组件的结构 -->
     <div class="demo">
        <h2>学校名称：{{schoolName}}</h2>
        <h2>学校地址：{{address}}</h2>
        <button @click="showSchoolName">点我提示学校地址</button>
    </div>
</template>
 <script>
  // 组件交互逻辑的代码【数据、方法等等】
  //  export const school = Vue.extend({//暴露方式：1
  export default {
    name:'MySchool',
      data() {
          return {
              schoolName: '北京大学',
              address: '北京'
          }
      },
      methods: {
          showSchoolName() {
            alert(this.schoolName);
          }
      },
  };

</script>

<style>
  /* 组件的样式 */
  .demo{
    background-color: orange;

  }
</style>
  
