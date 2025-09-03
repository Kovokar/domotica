<template>
  <div class="page-container">
    <AppHeader title="Cenas" />
    
    <main class="main-content">
      <p class="description">
        Crie e gerencie automações inteligentes para sua casa.
      </p>

      <LoadingState v-if="pending" />
      <ErrorState v-else-if="error" @retry="refresh" />
      
      <div v-else class="scenes-grid">
        <SceneCard 
          v-for="cena in cenas"
          :key="cena.id_cena"
          :cena="cena"
          @click="navegarParaCena(cena.id_cena)"
          @toggle="toggleCena(cena)"
          @execute="executarCena(cena.id_cena)"
        />
        <AddSceneCard @click="abrirModal" />
      </div>

      <SceneModal 
        v-if="modalAberto"
        :nova-cena="novaCena"
        @close="fecharModal"
        @submit="enviarFormulario"
      />
    </main>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

interface Dispositivo {
  id_dispositivo: number
  nome_dispositivo: string
  estado_desejado: boolean
}

interface Acao {
  id_acao: number
  intervalo_segundos: number
  dispositivo: Dispositivo
}

interface Cena {
  id_cena: number
  nome_cena: string
  ativo: boolean
  acoes: Acao[]
}

const {
  data: cenas,
  pending,
  error,
  refresh
} = await useFetch<Cena[]>('http://localhost:3000/api/cenas')

const modalAberto = ref(false)
const novaCena = ref({
  nome_cena: ''
})

function abrirModal() {
  modalAberto.value = true
}

function fecharModal() {
  modalAberto.value = false
  novaCena.value = { nome_cena: '' }
}

async function enviarFormulario() {
  await fetch('http://localhost:3000/api/cenas', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(novaCena.value)
  })
  fecharModal()
  await refresh()
}

function navegarParaCena(idCena: number) {
  navigateTo(`/cenas/${idCena}`)
}

async function toggleCena(cena: Cena) {
  await fetch(`http://localhost:3000/api/cenas/${cena.id_cena}`, {
    method: 'PUT',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ ativo: !cena.ativo })
  })
  await refresh()
}

async function executarCena(idCena: number) {
  try {
    await fetch(`http://localhost:3000/api/cenas/${idCena}/executar`, {
      method: 'POST'
    })
    // Mostrar feedback de sucesso
    console.log('Cena executada com sucesso!')
  } catch (error) {
    console.error('Erro ao executar cena:', error)
  }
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

.scenes-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 20px;
  width: 100%;
  max-width: 1000px;
  margin-top: 20px;
}

@media (max-width: 640px) {
  .scenes-grid {
    grid-template-columns: 1fr;
  }
}
</style>