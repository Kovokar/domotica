<template>
  <div class="page-container">
    <AppHeader :title="pageTitle" />
    
    <main class="main-content">
      <div v-if="comodo" class="room-header">
        <div class="room-info">
          <div class="room-icon-large" :style="{ color: comodo.cor }">
            {{ comodo.icone }}
          </div>
          <div class="room-details">
            <h2 class="room-name">{{ comodo.nome_comodo }}</h2>
            <p v-if="comodo.descricao" class="room-description">
              {{ comodo.descricao }}
            </p>
            <p class="device-count">
              {{ dispositivos?.length || 0 }} dispositivos
            </p>
          </div>
        </div>
        
        <button @click="voltarParaComodos" class="btn-back">
          ← Voltar
        </button>
      </div>

      <LoadingState v-if="pending" />
      <ErrorState v-else-if="error" @retry="refresh" />
      
      <div v-else-if="dispositivos?.length === 0" class="empty-state">
        <div class="empty-icon">📱</div>
        <p class="empty-text">Nenhum dispositivo encontrado neste cômodo</p>
        <button @click="adicionarDispositivo" class="btn-primary">
          Adicionar primeiro dispositivo
        </button>
      </div>
      
      <div v-else class="devices-grid">
        <DeviceCard 
          v-for="dispositivo in dispositivos"
          :key="dispositivo.id_dispositivo"
          :dispositivo="dispositivo"
          @click="toggleDispositivo(dispositivo)"
        />
        <AddDeviceCard @click="adicionarDispositivo" />
      </div>

      <DeviceModal 
        v-if="modalAberto"
        :novo-dispositivo="novoDispositivo"
        :comodos="[comodo]"
        @close="fecharModal"
        @submit="enviarFormulario"
      />
    </main>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'

interface Dispositivo {
  id_dispositivo: number
  nome_dispositivo: string
  estado_dispositivo: 'ligado' | 'desligado'
  icone: string
  id_comodo: number
}

interface Comodo {
  id_comodo: number
  nome_comodo: string
  descricao?: string
  icone: string
  cor?: string
}

const route = useRoute()
const comodoId = Number(route.params.id)

const { data: comodo } = await useFetch<Comodo>(`http://localhost:3000/api/comodos/${comodoId}`)

const {
  data: dispositivos,
  pending,
  error,
  refresh
} = await useFetch<Dispositivo[]>(`http://localhost:3000/api/dispositivos/comodo/${comodoId}`)

const modalAberto = ref(false)
const novoDispositivo = ref({
  nome_dispositivo: '',
  id_comodo: comodoId
})

const pageTitle = computed(() => 
  comodo.value ? `${comodo.value.icone} ${comodo.value.nome_comodo}` : 'Cômodo'
)

function voltarParaComodos() {
  navigateTo('/comodos')
}

function adicionarDispositivo() {
  modalAberto.value = true
}

function fecharModal() {
  modalAberto.value = false
  novoDispositivo.value = { nome_dispositivo: '', id_comodo: comodoId }
}

async function enviarFormulario() {
  await fetch('http://localhost:3000/api/dispositivos', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(novoDispositivo.value)
  })
  fecharModal()
  await refresh()
}

async function toggleDispositivo(dispositivo: Dispositivo) {
  const novoEstado = dispositivo.estado_dispositivo === 'ligado' ? 'desligado' : 'ligado'
  
  await fetch(`http://localhost:3000/api/dispositivos/${dispositivo.id_dispositivo}`, {
    method: 'PUT',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ estado_dispositivo: novoEstado })
  })
  
  await refresh()
}
</script>

<style scoped>
    .page-container {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    background-color: #121212;
    color: #f0f0f0;
    }

.main-content {
  flex: 1;
  padding: 20px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 24px;
}

.room-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  width: 100%;
  max-width: 800px;
  padding: 20px;
  background-color: #1e1e1e;
  border-radius: 12px;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.5);
}

.room-info {
  display: flex;
  align-items: center;
  gap: 20px;
}

.room-icon-large {
  font-size: 64px;
}

.room-details {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.room-name {
  font-size: 24px;
  font-weight: 600;
  color: #ffffff;
  margin: 0;
}

.room-description {
  font-size: 16px;
  color: #b0b0b0;
  margin: 0;
}

.device-count {
  font-size: 14px;
  color: #666;
  margin: 0;
}

.btn-back {
  padding: 10px 20px;
  border: none;
  border-radius: 8px;
  background: #333;
  color: #b0b0b0;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.btn-back:hover {
  background: #444;
  color: #fff;
}

.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16px;
  padding: 60px 20px;
  text-align: center;
}

.empty-icon {
  font-size: 64px;
  opacity: 0.5;
}

.empty-text {
  font-size: 18px;
  color: #b0b0b0;
  margin: 0;
}

.btn-primary {
  padding: 12px 24px;
  border: none;
  border-radius: 8px;
  background: #6200ee;
  color: #fff;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.btn-primary:hover {
  background: #7c4dff;
  transform: translateY(-1px);
}

.devices-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 20px;
  width: 100%;
  max-width: 800px;
}

@media (max-width: 768px) {
  .room-header {
    flex-direction: column;
    gap: 16px;
    align-items: flex-start;
  }
  
  .room-info {
    width: 100%;
  }
  
  .room-icon-large {
    font-size: 48px;
  }
  
  .room-name {
    font-size: 20px;
  }
}

@media (max-width: 640px) {
  .devices-grid {
    grid-template-columns: 1fr;
  }
}
</style>