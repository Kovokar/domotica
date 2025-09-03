<template>
  <div class="page-container">
    <AppHeader title="Cômodos" />
    
    <main class="main-content">
      <p class="description">
        Gerencie os cômodos da sua casa.
      </p>

      <LoadingState v-if="pending" />
      <ErrorState v-else-if="error" @retry="refresh" />
      
      <div v-else class="rooms-grid">
        <RoomCard 
          v-for="comodo in comodos"
          :key="comodo.id_comodo"
          :comodo="comodo"
          @click="navegarParaComodo(comodo.id_comodo)"
        />
        <AddRoomCard @click="abrirModal" />
      </div>

      <RoomModal 
        v-if="modalAberto"
        :novo-comodo="novoComodo"
        @close="fecharModal"
        @submit="enviarFormulario"
      />
    </main>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

interface Comodo {
  id_comodo: number
  nome_comodo: string
  descricao?: string
  icone: string
  cor?: string
}

const {
  data: comodos,
  pending,
  error,
  refresh
} = await useFetch<Comodo[]>('http://localhost:3000/api/comodos')

const modalAberto = ref(false)
const novoComodo = ref({
  nome_comodo: '',
  descricao: '',
  icone: '🏠',
  cor: '#6200ee'
})

function abrirModal() {
  modalAberto.value = true
}

function fecharModal() {
  modalAberto.value = false
  novoComodo.value = { 
    nome_comodo: '', 
    descricao: '', 
    icone: '🏠',
    cor: '#6200ee'
  }
}

async function enviarFormulario() {
  await fetch('http://localhost:3000/api/comodos', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(novoComodo.value)
  })
  fecharModal()
  await refresh()
}

function navegarParaComodo(idComodo: number) {
  navigateTo(`/comodos/${idComodo}`)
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

.rooms-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 20px;
  width: 100%;
  max-width: 800px;
  margin-top: 20px;
}

@media (max-width: 640px) {
  .rooms-grid {
    grid-template-columns: 1fr;
  }
}
</style>