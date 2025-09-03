<template>
  <div class="app-layout">
    <slot />
    <NavigationMenu />
  </div>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html, body {
  height: 100%;
  background-color: #121212;
  color: #f0f0f0;
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
}

body {
  margin: 0 !important;
  padding: 0 !important;
}

.app-layout {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

@media (max-width: 640px) {
  .app-layout {
    padding-bottom: 80px; /* Espaço para navegação fixa no mobile */
  }
}
</style>