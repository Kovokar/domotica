<template>
  <header class="header">
    <h1 class="title">{{ title }}</h1>
    <div class="user-avatar">
      U
    </div>
  </header>
</template>

<script setup lang="ts">
defineProps<{
  title: string
}>()
</script>

<style scoped>
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px 20px;
  background-color: #1e1e1e;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.5);
}

.title {
  color: #ffffff;
  font-size: 20px;
  font-weight: bold;
  margin: 0;
}

.user-avatar {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background-color: #6200ee;
  display: flex;
  justify-content: center;
  align-items: center;
  color: white;
  font-size: 16px;
  font-weight: bold;
}

@media (max-width: 350px) {
  .title {
    font-size: 18px;
  }
}
</style>