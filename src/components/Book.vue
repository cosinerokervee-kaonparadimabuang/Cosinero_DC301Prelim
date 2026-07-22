<script setup>
defineProps({
  bookName: String,
  author: String,
  isSold: Boolean
})
</script>

<template>
  <div :class="{ sold: isSold }">
    <h3>{{ bookName }}</h3>
    <p>{{ author }}</p>
  </div>
</template>

<style scoped>
.sold {
  color: red;
  font-weight: bold;
}
</style>