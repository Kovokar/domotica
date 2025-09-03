<template>
  <div class="device-card">
    <div class="device-icon">{{ dispositivo.icone }}</div>
    <div class="device-name">{{ dispositivo.nome_dispositivo }}</div>
    <div class="device-state" :class="stateClass">
      {{ stateText }}
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'

interface Dispositivo {
  id_dispositivo: number
  nome_dispositivo: string
  estado_dispositivo: 'ligado' | 'desligado'
  icone: string
}

const props = defineProps<{
  dispositivo: Dispositivo
}>()

const stateClass = computed(() => 
  props.dispositivo.estado_dispositivo === 'ligado' ? 'state-on' : 'state-off'
)

const stateText = computed(() => 
  props.dispositivo.estado_dispositivo === 'ligado' ? 'Ligado' : 'Desligado'
)
</script>

<style scoped>
.device-card {
  background-color: #1e1e1e;
  padding: 24px;
  border-radius: 12px;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.5);
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  transition: all 0.3s ease;
  cursor: pointer;
}

.device-card:hover {
  background-color: #2a2a2a;
  transform: translateY(-2px);
}

.device-icon {
  font-size: 48px;
  margin-bottom: 12px;
}

.device-name {
  font-size: 18px;
  font-weight: 600;
  color: #ffffff;
  margin-bottom: 8px;
}

.device-state {
  font-size: 14px;
  font-weight: 500;
  padding: 4px 12px;
  border-radius: 16px;
}

.state-on {
  color: #00e676;
  background-color: rgba(0, 230, 118, 0.1);
}

.state-off {
  color: #f44336;
  background-color: rgba(244, 67, 54, 0.1);
}

@media (max-width: 350px) {
  .device-card {
    padding: 20px;
  }
  
  .device-icon {
    font-size: 40px;
  }
  
  .device-name {
    font-size: 16px;
  }
  
  .device-state {
    font-size: 12px;
  }
}
</style>