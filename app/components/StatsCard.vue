<template>
  <div class="stats-container">
    <div class="stat-card">
      <div class="stat-icon">🏠</div>
      <div class="stat-content">
        <div class="stat-value">{{ totalComodos }}</div>
        <div class="stat-label">Cômodos</div>
      </div>
    </div>
    
    <div class="stat-card">
      <div class="stat-icon">📱</div>
      <div class="stat-content">
        <div class="stat-value">{{ totalDispositivos }}</div>
        <div class="stat-label">Dispositivos</div>
      </div>
    </div>
    
    <div class="stat-card">
      <div class="stat-icon">✅</div>
      <div class="stat-content">
        <div class="stat-value">{{ dispositivosLigados }}</div>
        <div class="stat-label">Ligados</div>
      </div>
    </div>
    
    <div class="stat-card">
      <div class="stat-icon">❌</div>
      <div class="stat-content">
        <div class="stat-value">{{ dispositivosDesligados }}</div>
        <div class="stat-label">Desligados</div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
interface Dispositivo {
  id_dispositivo: number
  estado_dispositivo: 'ligado' | 'desligado'
}

interface Comodo {
  id_comodo: number
}

const props = defineProps<{
  comodos?: Comodo[]
  dispositivos?: Dispositivo[]
}>()

const totalComodos = computed(() => props.comodos?.length || 0)
const totalDispositivos = computed(() => props.dispositivos?.length || 0)
const dispositivosLigados = computed(() => 
  props.dispositivos?.filter(d => d.estado_dispositivo === 'ligado').length || 0
)
const dispositivosDesligados = computed(() => 
  props.dispositivos?.filter(d => d.estado_dispositivo === 'desligado').length || 0
)
</script>

<style scoped>
.stats-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 16px;
  width: 100%;
  max-width: 800px;
  margin-bottom: 24px;
}

.stat-card {
  background: linear-gradient(135deg, #1e1e1e, #2a2a2a);
  padding: 20px;
  border-radius: 12px;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.3);
  display: flex;
  align-items: center;
  gap: 16px;
  transition: transform 0.2s ease;
}

.stat-card:hover {
  transform: translateY(-2px);
}

.stat-icon {
  font-size: 32px;
  opacity: 0.8;
}

.stat-content {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.stat-value {
  font-size: 28px;
  font-weight: 700;
  color: #ffffff;
}

.stat-label {
  font-size: 14px;
  color: #b0b0b0;
  font-weight: 500;
}

@media (max-width: 640px) {
  .stats-container {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .stat-card {
    padding: 16px;
  }
  
  .stat-icon {
    font-size: 24px;
  }
  
  .stat-value {
    font-size: 24px;
  }
  
  .stat-label {
    font-size: 12px;
  }
}
</style>