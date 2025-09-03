<template>
  <div class="error-container">
    <div class="error-icon">⚠️</div>
    <p class="error-text">Erro ao carregar dispositivos</p>
    <button @click="$emit('retry')" class="retry-button">
      Tentar novamente
    </button>
  </div>
</template>

<script setup lang="ts">
defineEmits<{
  retry: []
}>()
</script>

<style scoped>
.error-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16px;
  padding: 40px;
}

.error-icon {
  font-size: 48px;
}

.error-text {
  color: #f44336;
  font-size: 16px;
  margin: 0;
}

.retry-button {
  padding: 8px 16px;
  border: none;
  border-radius: 6px;
  background: #6200ee;
  color: #fff;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease;
}

.retry-button:hover {
  background: #7c4dff;
}
</style>