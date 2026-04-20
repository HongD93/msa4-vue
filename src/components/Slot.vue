<script setup>
import { ref } from 'vue';
import SlotChild from './SlotChild.vue';

const cnt = ref(0);
</script>

<template>
  <h1>슬롯</h1>
  <SlotChild>
    <h2>보내줄 슬롯: {{ cnt }}</h2>
  </SlotChild>
</template>

<style>

</style>