//Student.vue
<template>
  <!-- 组件的结构 -->
  <div>
    <h2>学生名称：{{ name }}</h2>
    <h2>学校年龄：{{ age }}</h2>
    <h2>学生成绩：{{ score }}</h2>
  </div>
</template>
<script>
export default {
  name: 'MyStudent',
  data() {
    return {
      name: '张三',
      age: 26,
      score: 95,
    };
  },
};
</script>

  
