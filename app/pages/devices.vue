<template>
  <div class="page-container">
    <AppHeader title="Dispositivos" />
    
    <main class="main-content">
      <p class="description">
        Explore os dispositivos disponíveis abaixo.
      </p>

      <LoadingState v-if="pending" />
      <ErrorState v-else-if="error" />
      
      <div v-else class="devices-grid">
        <DeviceCard 
          v-for="dispositivo in dispositivos"
          :key="dispositivo.id_dispositivo"
          :dispositivo="dispositivo"
        />
        <AddDeviceCard @click="abrirModal" />
      </div>

      <!-- <DeviceModal 
        v-if="modalAberto"
        :novo-dispositivo="novoDispositivo"
        @close="fecharModal"
        @submit="enviarFormulario"
      /> -->
    </main>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

interface Dispositivo {
  id_dispositivo: number
  nome_dispositivo: string
  estado_dispositivo: 'ligado' | 'desligado'
  icone: string
}

interface Comodo {
  id_comodo: number
  nome_comodo: string
  icone: string
}

const {
  data: dispositivos,
  pending,
  error
} = await useFetch<Dispositivo[]>('http://localhost:3000/api/dispositivos')

const { data: comodos } = await useFetch<Comodo[]>('http://localhost:3000/api/comodos')

const modalAberto = ref(false)
const novoDispositivo = ref({
  nome_dispositivo: '',
  id_comodo: '' as number | string
})

function abrirModal() {
  modalAberto.value = true
}

function fecharModal() {
  modalAberto.value = false
  novoDispositivo.value = { nome_dispositivo: '', id_comodo: '' }
}

async function enviarFormulario() {
  await fetch('http://localhost:3000/api/dispositivos', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(novoDispositivo.value)
  })
  fecharModal()
  location.reload()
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
}

.description {
  font-size: 18px;
  color: #b0b0b0;
  margin-bottom: 20px;
  text-align: center;
}

.devices-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 20px;
  width: 100%;
  max-width: 800px;
  margin-top: 20px;
}

@media (max-width: 640px) {
  .devices-grid {
    grid-template-columns: 1fr;
  }
}
</style>