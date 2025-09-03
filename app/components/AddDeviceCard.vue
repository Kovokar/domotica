<template>
  <div class="add-device-card" @click="$emit('click')">
    <div class="add-icon">+</div>
    <div class="add-text">Adicionar dispositivo</div>
  </div>
</template>

<script setup lang="ts">
defineEmits<{
  click: []
}>()
</script>

<style scoped>
.add-device-card {
  background-color: #1e1e1e;
  padding: 24px;
  border-radius: 12px;
  border: 2px dashed #6200ee;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  cursor: pointer;
  transition: all 0.3s ease;
  min-height: 140px;
  justify-content: center;
}

.add-device-card:hover {
  background-color: #2a2a2a;
  border-color: #bb86fc;
  transform: translateY(-2px);
}

.add-icon {
  font-size: 48px;
  font-weight: bold;
  color: #6200ee;
  margin-bottom: 12px;
}

.add-text {
  font-size: 16px;
  font-weight: 600;
  color: #bb86fc;
}
</style>