<template>
  <nav class="navigation">
    <NuxtLink to="/comodos" class="nav-item" :class="{ active: isActive('/comodos') }">
      <div class="nav-icon">🏠</div>
      <span class="nav-label">Cômodos</span>
    </NuxtLink>
    
    <NuxtLink to="/dispositivos" class="nav-item" :class="{ active: isActive('/dispositivos') }">
      <div class="nav-icon">📱</div>
      <span class="nav-label">Dispositivos</span>
    </NuxtLink>
  </nav>
</template>

<script setup lang="ts">
const route = useRoute()

function isActive(path: string): boolean {
  return route.path.startsWith(path)
}
</script>

<style scoped>
.navigation {
  display: flex;
  gap: 8px;
  padding: 16px 20px;
  background-color: #1e1e1e;
  border-top: 1px solid #333;
}

.nav-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
  padding: 12px 16px;
  border-radius: 8px;
  text-decoration: none;
  color: #b0b0b0;
  transition: all 0.2s ease;
  min-width: 80px;
}

.nav-item:hover {
  background-color: #2a2a2a;
  color: #fff;
}

.nav-item.active {
  background-color: #6200ee;
  color: #fff;
}

.nav-icon {
  font-size: 24px;
}

.nav-label {
  font-size: 12px;
  font-weight: 500;
}

@media (max-width: 640px) {
  .navigation {
    position: fixed;
    bottom: 0;
    left: 0;
    right: 0;
    z-index: 40;
    justify-content: center;
  }
  
  .nav-item {
    flex: 1;
    max-width: 120px;
  }
}
</style>