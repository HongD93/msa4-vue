<script setup>
// 자식 컴포넌트에서는 defineProps()를 이용해 넘어온 데이터 선언
// 이때 부모 컴포넌트에서 넘겨줄 때 사용한 키를 사용해 선언
// 데이터 타입도 지정
// const props = defineProps({
//   'cnt': Number
// });

// 이렇게 받아도 사용가능, 단 배열로 받아야함
defineProps(['cnt', 'page']);

// 자식 컴포넌트에서는 difineEmits()를 이용해 넘어온 컴포넌트 이벤트 선언
// 이때 부모 컴포넌트에서 넘겨줄 때 사용한 이벤트 명을 사용해 선언
const emit = defineEmits(['minusCnt']);
</script>

<template>
  <h1>{{ page }}프롭스 자식 컴포넌트: {{ cnt }}</h1>
  <button type="button" @click="$emit('minusCnt', 1)">감소(자식쪽)</button>
</template>

<style scoped>

</style>