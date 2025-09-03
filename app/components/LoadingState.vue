<template>
  <div class="loading-container">
    <div class="loading-spinner"></div>
    <p class="loading-text">Carregando dispositivos...</p>
  </div>
</template>

<style scoped>
.loading-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16px;
  padding: 40px;
}

.loading-spinner {
  width: 40px;
  height: 40px;
  border: 3px solid #333;
  border-top: 3px solid #6200ee;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

.loading-text {
  color: #b0b0b0;
  font-size: 16px;
  margin: 0;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}
</style>