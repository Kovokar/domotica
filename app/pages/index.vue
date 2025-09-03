<template>
  <div class="container">
    <div class="hero-section">
      <h1>Automação Residencial</h1>
      <p class="subtitle">Controle sua casa inteligente de forma simples e intuitiva</p>
    </div>
    
    <div class="navigation-cards">
      <NuxtLink to="/devices" class="nav-card devices-card">
        <div class="card-icon">
          <i class="fas fa-plug"></i>
        </div>
        <h3>Dispositivos</h3>
        <p>Adicione e gerencie seus dispositivos inteligentes</p>
        <div class="card-stats">
          <span><i class="fas fa-lightbulb"></i> Lâmpadas</span>
          <span><i class="fas fa-fan"></i> Ventiladores</span>
          <span><i class="fas fa-video"></i> Câmeras</span>
        </div>
        <div class="card-arrow">
          <i class="fas fa-arrow-right"></i>
        </div>
      </NuxtLink>

      <NuxtLink to="/rooms" class="nav-card rooms-card">
        <div class="card-icon">
          <i class="fas fa-home"></i>
        </div>
        <h3>Cômodos</h3>
        <p>Configure os ambientes da sua casa</p>
        <div class="card-stats">
          <span><i class="fas fa-couch"></i> Sala</span>
          <span><i class="fas fa-bed"></i> Quartos</span>
          <span><i class="fas fa-utensils"></i> Cozinha</span>
        </div>
        <div class="card-arrow">
          <i class="fas fa-arrow-right"></i>
        </div>
      </NuxtLink>

      <NuxtLink to="/scenes" class="nav-card scenes-card">
        <div class="card-icon">
          <i class="fas fa-magic"></i>
        </div>
        <h3>Cenas</h3>
        <p>Crie cenários automatizados personalizados</p>
        <div class="card-stats">
          <span><i class="fas fa-moon"></i> Modo Noite</span>
          <span><i class="fas fa-glass-cheers"></i> Festa</span>
          <span><i class="fas fa-shield-alt"></i> Segurança</span>
        </div>
        <div class="card-arrow">
          <i class="fas fa-arrow-right"></i>
        </div>
      </NuxtLink>
    </div>

    <div class="features-section">
      <h2>Recursos Principais</h2>
      <div class="features-grid">
        <div class="feature-item">
          <div class="feature-icon">
            <i class="fas fa-mobile-alt"></i>
          </div>
          <h4>Controle Remoto</h4>
          <p>Controle seus dispositivos de qualquer lugar</p>
        </div>
        
        <div class="feature-item">
          <div class="feature-icon">
            <i class="fas fa-clock"></i>
          </div>
          <h4>Automação</h4>
          <p>Configure horários e condições automáticas</p>
        </div>
        
        <div class="feature-item">
          <div class="feature-icon">
            <i class="fas fa-chart-line"></i>
          </div>
          <h4>Monitoramento</h4>
          <p>Acompanhe o consumo e status dos dispositivos</p>
        </div>
        
        <div class="feature-item">
          <div class="feature-icon">
            <i class="fas fa-shield-alt"></i>
          </div>
          <h4>Segurança</h4>
          <p>Mantenha sua casa protegida 24/7</p>
        </div>
      </div>
    </div>

    <div class="quick-actions">
      <h2>Ações Rápidas</h2>
      <div class="actions-grid">
        <button class="action-btn active-btn">
          <i class="fas fa-power-off"></i>
          <span>Ligar Tudo</span>
        </button>
        
        <button class="action-btn">
          <i class="fas fa-moon"></i>
          <span>Modo Noite</span>
        </button>
        
        <button class="action-btn">
          <i class="fas fa-door-open"></i>
          <span>Sair de Casa</span>
        </button>
        
        <button class="action-btn emergency-btn">
          <i class="fas fa-exclamation-triangle"></i>
          <span>Emergência</span>
        </button>
      </div>
    </div>
    
    <Footer/>
  </div>
</template>

<script setup lang="ts">
import Footer from '~/components/Footer.vue'

// Meta tags para SEO
useHead({
  title: 'Automação Residencial - Página Inicial',
  meta: [
    { name: 'description', content: 'Sistema de automação residencial para controle inteligente da sua casa' }
  ]
})
</script>

<style scoped>
.container {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  font-family: 'Arial', sans-serif;
}

.hero-section {
  text-align: center;
  padding: 60px 20px 40px;
  color: white;
}

.hero-section h1 {
  font-size: 3.5rem;
  margin-bottom: 15px;
  text-shadow: 0 3px 6px rgba(0,0,0,0.3);
  font-weight: bold;
}

.subtitle {
  font-size: 1.3rem;
  opacity: 0.9;
  margin-bottom: 0;
}

.navigation-cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 30px;
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px 40px;
}

.nav-card {
  background: rgba(255,255,255,0.95);
  border-radius: 20px;
  padding: 30px;
  text-decoration: none;
  color: inherit;
  transition: all 0.3s ease;
  box-shadow: 0 10px 30px rgba(0,0,0,0.1);
  position: relative;
  overflow: hidden;
  display: block;
}

.nav-card:hover {
  transform: translateY(-10px) scale(1.02);
  box-shadow: 0 20px 50px rgba(0,0,0,0.2);
}

.nav-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 5px;
  transition: all 0.3s ease;
}

.devices-card::before {
  background: linear-gradient(90deg, #667eea, #764ba2);
}

.rooms-card::before {
  background: linear-gradient(90deg, #74b9ff, #0984e3);
}

.scenes-card::before {
  background: linear-gradient(90deg, #fd79a8, #e84393);
}

.nav-card:hover::before {
  height: 8px;
}

.card-icon {
  width: 70px;
  height: 70px;
  margin: 0 auto 20px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s ease;
}

.devices-card .card-icon {
  background: linear-gradient(135deg, #667eea, #764ba2);
}

.rooms-card .card-icon {
  background: linear-gradient(135deg, #74b9ff, #0984e3);
}

.scenes-card .card-icon {
  background: linear-gradient(135deg, #fd79a8, #e84393);
}

.nav-card:hover .card-icon {
  transform: scale(1.1) rotate(10deg);
}

.card-icon i {
  font-size: 32px;
  color: white;
}

.nav-card h3 {
  font-size: 1.8rem;
  margin-bottom: 12px;
  color: #333;
  text-align: center;
}

.nav-card p {
  color: #666;
  text-align: center;
  margin-bottom: 20px;
  line-height: 1.5;
}

.card-stats {
  display: flex;
  justify-content: space-around;
  margin-bottom: 20px;
  flex-wrap: wrap;
  gap: 10px;
}

.card-stats span {
  display: flex;
  align-items: center;
  gap: 5px;
  font-size: 0.85rem;
  color: #888;
  background: #f8f9fa;
  padding: 5px 10px;
  border-radius: 15px;
}

.card-arrow {
  text-align: center;
  opacity: 0;
  transition: all 0.3s ease;
}

.nav-card:hover .card-arrow {
  opacity: 1;
  transform: translateX(10px);
}

.card-arrow i {
  font-size: 20px;
  color: #667eea;
}

.features-section {
  max-width: 1200px;
  margin: 0 auto;
  padding: 40px 20px;
  text-align: center;
}

.features-section h2 {
  font-size: 2.5rem;
  color: white;
  margin-bottom: 30px;
  text-shadow: 0 2px 4px rgba(0,0,0,0.3);
}

.features-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 25px;
}

.feature-item {
  background: rgba(255,255,255,0.1);
  backdrop-filter: blur(10px);
  border-radius: 15px;
  padding: 25px;
  color: white;
  transition: all 0.3s ease;
}

.feature-item:hover {
  background: rgba(255,255,255,0.2);
  transform: translateY(-5px);
}

.feature-icon {
  width: 50px;
  height: 50px;
  margin: 0 auto 15px;
  background: rgba(255,255,255,0.2);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.feature-icon i {
  font-size: 24px;
}

.feature-item h4 {
  margin-bottom: 10px;
  font-size: 1.2rem;
}

.feature-item p {
  opacity: 0.9;
  line-height: 1.4;
}

.quick-actions {
  max-width: 1200px;
  margin: 0 auto;
  padding: 40px 20px 60px;
  text-align: center;
}

.quick-actions h2 {
  font-size: 2.5rem;
  color: white;
  margin-bottom: 30px;
  text-shadow: 0 2px 4px rgba(0,0,0,0.3);
}

.actions-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 20px;
}

.action-btn {
  background: rgba(255,255,255,0.15);
  backdrop-filter: blur(10px);
  border: 2px solid rgba(255,255,255,0.3);
  border-radius: 15px;
  padding: 20px;
  color: white;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
  font-weight: bold;
}

.action-btn:hover {
  background: rgba(255,255,255,0.25);
  transform: translateY(-3px);
  border-color: rgba(255,255,255,0.5);
}

.action-btn i {
  font-size: 24px;
}

.active-btn {
  background: rgba(76, 175, 80, 0.3);
  border-color: rgba(76, 175, 80, 0.8);
}

.emergency-btn {
  background: rgba(244, 67, 54, 0.3);
  border-color: rgba(244, 67, 54, 0.8);
}

.emergency-btn:hover {
  background: rgba(244, 67, 54, 0.5);
}

@media (max-width: 768px) {
  .hero-section h1 {
    font-size: 2.5rem;
  }
  
  .hero-section {
    padding: 40px 20px 30px;
  }
  
  .navigation-cards {
    grid-template-columns: 1fr;
    gap: 20px;
  }
  
  .nav-card {
    padding: 25px;
  }
  
  .features-section h2,
  .quick-actions h2 {
    font-size: 2rem;
  }
  
  .card-stats {
    justify-content: center;
  }
  
  .actions-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 480px) {
  .hero-section h1 {
    font-size: 2rem;
  }
  
  .subtitle {
    font-size: 1.1rem;
  }
  
  .actions-grid {
    grid-template-columns: 1fr;
  }
}
</style>