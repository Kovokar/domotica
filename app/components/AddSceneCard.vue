<template>
  <div class="add-scene-card" @click="$emit('click')">
    <div class="add-icon">+</div>
    <div class="add-text">Criar nova cena</div>
    <div class="add-description">Automatize suas tarefas</div>
  </div>
</template>

<script setup lang="ts">
defineEmits<{
  click: []
}>()
</script>

<style scoped>
.add-scene-card {
  background-color: #1e1e1e;
  border-radius: 16px;
  border: 2px dashed #6200ee;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  cursor: pointer;
  transition: all 0.3s ease;
  min-height: 240px;
  padding: 24px;
}

.add-scene-card:hover {
  background-color: #2a2a2a;
  border-color: #bb86fc;
  transform: translateY(-2px);
}

.add-icon {
  font-size: 48px;
  font-weight: bold;
  color: #6200ee;
  margin-bottom: 16px;
}

.add-text {
  font-size: 18px;
  font-weight: 600;
  color: #bb86fc;
  margin-bottom: 8px;
}

.add-description {
  font-size: 14px;
  color: #666;
}
</style>