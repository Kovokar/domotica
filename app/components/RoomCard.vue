<template>
  <div class="room-card" :style="{ borderColor: comodo.cor }" @click="$emit('click')">
    <div class="room-icon" :style="{ color: comodo.cor }">
      {{ comodo.icone }}
    </div>
    <div class="room-name">{{ comodo.nome_comodo }}</div>
    <div v-if="comodo.descricao" class="room-description">
      {{ comodo.descricao }}
    </div>
    <div class="room-id">ID: {{ comodo.id_comodo }}</div>
  </div>
</template>

<script setup lang="ts">
interface Comodo {
  id_comodo: number
  nome_comodo: string
  descricao?: string
  icone: string
  cor?: string
}

defineProps<{
  comodo: Comodo
}>()

defineEmits<{
  click: []
}>()
</script>

<style scoped>
.room-card {
  background-color: #1e1e1e;
  padding: 24px;
  border-radius: 12px;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.5);
  border: 2px solid #333;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  transition: all 0.3s ease;
  cursor: pointer;
  min-height: 160px;
}

.room-card:hover {
  background-color: #2a2a2a;
  transform: translateY(-2px);
  box-shadow: 0 6px 16px rgba(0, 0, 0, 0.7);
}

.room-icon {
  font-size: 48px;
  margin-bottom: 12px;
}

.room-name {
  font-size: 18px;
  font-weight: 600;
  color: #ffffff;
  margin-bottom: 8px;
}

.room-description {
  font-size: 14px;
  color: #b0b0b0;
  margin-bottom: 8px;
  text-align: center;
}

.room-id {
  font-size: 12px;
  color: #666;
  margin-top: auto;
}

@media (max-width: 350px) {
  .room-card {
    padding: 20px;
  }
  
  .room-icon {
    font-size: 40px;
  }
  
  .room-name {
    font-size: 16px;
  }
  
  .room-description {
    font-size: 12px;
  }
}
</style>