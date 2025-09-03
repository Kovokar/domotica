<template class="ainnnnnn">

<body style="
    margin-top: 0px;
    margin-bottom: 0px;
    margin-left: 0px;
"></body>

  <div class="page-container">
    <!-- Cabeçalho -->
    <AppHeader title="Smart Home" />

    <!-- Conteúdo principal -->
    <main class="main-content">
      <section class="welcome-content">
        <div class="welcome-icon">🏠</div>
        <h1 class="welcome-title">Bem-vindo ao Smart Home</h1>
        <p class="welcome-description">
          Gerencie seus dispositivos inteligentes de forma simples e intuitiva
        </p>

        <!-- Estatísticas -->
        <div v-if="pending" class="loading">Carregando...</div>
        <div v-else-if="error" class="error"></div>
        <div v-else class="stats">
          <div class="stat-card">
            <span class="stat-number">{{ comodos?.length || 0 }}</span>
            <span class="stat-label">Cômodos</span>
          </div>
          <div class="stat-card">
            <span class="stat-number">{{ dispositivos?.length || 0 }}</span>
            <span class="stat-label">Dispositivos</span>
          </div>
        </div>

        <!-- Botões de ação -->
        <div class="action-buttons">
          <NuxtLink to="/rooms" class="btn btn-primary">
            🏠 Ver Cômodos
          </NuxtLink>
          <NuxtLink to="/devices" class="btn btn-secondary">
            📱 Ver Dispositivos
          </NuxtLink>
          <NuxtLink to="/scenes" class="btn btn-tertiary">
            🎬 Ver Cenas
          </NuxtLink>
        </div>
      </section>
    </main>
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

const config = useRuntimeConfig()

const {
  data: comodos,
  pending,
  error
} = await useFetch<Comodo[]>(`${config.public.apiBase}/api/comodos`)

const { data: dispositivos } = await useFetch<Dispositivo[]>(
  `${config.public.apiBase}/api/dispositivos`
)
</script>

<style scoped>
.page-container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background: #121212;
  color: #fff;
}

.main-content {
  flex: 1;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 2rem;
}

.welcome-content {
  text-align: center;
  max-width: 600px;
}

.welcome-icon {
  font-size: 4rem;
  margin-bottom: 1rem;
}

.welcome-title {
  font-size: 2rem;
  font-weight: bold;
  margin-bottom: 0.5rem;
}

.welcome-description {
  font-size: 1.1rem;
  color: #bbb;
  margin-bottom: 2rem;
}

/* Stats */
.stats {
  display: flex;
  justify-content: center;
  gap: 2rem;
  margin-bottom: 2rem;
}

.stat-card {
  background: #1e1e1e;
  padding: 1rem 2rem;
  border-radius: 12px;
  text-align: center;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.5);
}

.stat-number {
  font-size: 2rem;
  font-weight: bold;
  color: #00e676;
}

.stat-label {
  font-size: 0.9rem;
  color: #bbb;
}

/* Ações */
.action-buttons {
  display: flex;
  gap: 1rem;
  justify-content: center;
  flex-wrap: wrap;
}

.btn {
  padding: 0.8rem 1.6rem;
  border-radius: 8px;
  font-weight: bold;
  text-decoration: none;
  transition: all 0.3s ease;
}

.btn-primary {
  background: #6200ee;
  color: #fff;
}

.btn-primary:hover {
  background: #4500b5;
}

.btn-secondary {
  background: #1e1e1e;
  color: #fff;
  border: 1px solid #333;
}

.btn-secondary:hover {
  background: #2a2a2a;
}

.btn-tertiary {
  background: #2d6a4f;
  color: #fff;
}

.btn-tertiary:hover {
  background: #1b4332;
}

.loading {
  color: #bbb;
  margin-bottom: 1rem;
}

.error {
  color: #f44336;
  margin-bottom: 1rem;
}
</style>
