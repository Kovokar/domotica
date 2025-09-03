<template>
  <div class="container">
    <h1>Criar Cenas</h1>
    <p class="subtitle">Configure cenários automatizados para controlar múltiplos dispositivos</p>
    
    <div class="form-container">
      <form @submit.prevent="addScene" class="scene-form">
        <div class="form-group">
          <label for="sceneName">Nome da Cena</label>
          <input 
            v-model="newScene.name" 
            type="text" 
            id="sceneName" 
            placeholder="Ex: Modo Noite"
            required
          />
        </div>
        
        <div class="form-group">
          <label for="sceneType">Tipo de Cena</label>
          <select v-model="newScene.type" id="sceneType" required>
            <option value="">Selecione o tipo</option>
            <option value="noite">Modo Noite</option>
            <option value="festa">Modo Festa</option>
            <option value="trabalho">Modo Trabalho</option>
            <option value="cinema">Modo Cinema</option>
            <option value="descanso">Modo Descanso</option>
            <option value="economizar">Modo Economia</option>
            <option value="seguranca">Modo Segurança</option>
            <option value="despertar">Despertar</option>
            <option value="sair-casa">Sair de Casa</option>
            <option value="chegar-casa">Chegar em Casa</option>
          </select>
        </div>
        
        <div class="form-group">
          <label for="sceneIcon">Ícone</label>
          <select v-model="newScene.icon" id="sceneIcon" required>
            <option value="">Selecione um ícone</option>
            <option value="fa-moon">🌙 Lua (Modo Noite)</option>
            <option value="fa-glass-cheers">🎉 Festa</option>
            <option value="fa-briefcase">💼 Trabalho</option>
            <option value="fa-film">🎬 Cinema</option>
            <option value="fa-bed">🛏️ Descanso</option>
            <option value="fa-leaf">🍃 Economia</option>
            <option value="fa-shield-alt">🛡️ Segurança</option>
            <option value="fa-sun">☀️ Despertar</option>
            <option value="fa-door-open">🚪 Sair</option>
            <option value="fa-home">🏠 Chegar</option>
          </select>
        </div>
        
        <div class="form-group">
          <label>Dispositivos Afetados</label>
          <div class="devices-selection">
            <div 
              v-for="device in availableDevices" 
              :key="device.id"
              class="device-checkbox"
            >
              <input 
                type="checkbox" 
                :id="`device-${device.id}`"
                :value="device"
                v-model="newScene.devices"
              />
              <label :for="`device-${device.id}`">
                <i :class="device.icon"></i>
                {{ device.name }} ({{ device.room }})
              </label>
            </div>
          </div>
        </div>
        
        <div class="form-group">
          <label for="sceneDescription">Descrição (Opcional)</label>
          <textarea 
            v-model="newScene.description" 
            id="sceneDescription" 
            placeholder="Descreva o que esta cena faz"
            rows="3"
          ></textarea>
        </div>
        
        <div class="form-group checkbox-group">
          <label class="checkbox-label">
            <input type="checkbox" v-model="newScene.autoTrigger" />
            <span class="checkmark"></span>
            Ativar automaticamente
          </label>
          
          <div v-if="newScene.autoTrigger" class="auto-trigger-options">
            <div class="trigger-time">
              <label for="triggerTime">Horário:</label>
              <input 
                type="time" 
                id="triggerTime"
                v-model="newScene.triggerTime"
              />
            </div>
            
            <div class="trigger-days">
              <label>Dias da semana:</label>
              <div class="days-selection">
                <label v-for="day in weekDays" :key="day.value" class="day-checkbox">
                  <input 
                    type="checkbox" 
                    :value="day.value"
                    v-model="newScene.triggerDays"
                  />
                  {{ day.label }}
                </label>
              </div>
            </div>
          </div>
        </div>
        
        <button type="submit" class="btn-primary">
          <i class="fas fa-magic"></i>
          Criar Cena
        </button>
      </form>
    </div>
    
    <div v-if="scenes.length > 0" class="scenes-list">
      <h2>Cenas Criadas</h2>
      <div class="scenes-grid">
        <div 
          v-for="scene in scenes" 
          :key="scene.id" 
          class="scene-card"
          :class="{ active: scene.isActive }"
        >
          <div class="scene-icon">
            <i :class="`fas ${scene.icon}`"></i>
          </div>
          <h3>{{ scene.name }}</h3>
          <p class="scene-type">{{ getSceneTypeLabel(scene.type) }}</p>
          
          <div class="scene-devices">
            <span class="device-count">
              <i class="fas fa-plug"></i>
              {{ scene.devices.length }} dispositivos
            </span>
          </div>
          
          <div v-if="scene.autoTrigger" class="auto-trigger-info">
            <i class="fas fa-clock"></i>
            {{ scene.triggerTime }} - {{ formatTriggerDays(scene.triggerDays) }}
          </div>
          
          <div v-if="scene.description" class="scene-description">
            {{ scene.description }}
          </div>
          
          <div class="scene-actions">
            <button 
              @click="toggleScene(scene.id)" 
              class="btn-toggle"
              :class="{ active: scene.isActive }"
            >
              <i :class="scene.isActive ? 'fas fa-stop' : 'fas fa-play'"></i>
              {{ scene.isActive ? 'Desativar' : 'Ativar' }}
            </button>
            
            <button @click="editScene(scene)" class="btn-edit">
              <i class="fas fa-edit"></i>
            </button>
            
            <button @click="removeScene(scene.id)" class="btn-remove">
              <i class="fas fa-trash"></i>
            </button>
          </div>
        </div>
      </div>
    </div>
    
    <Footer/>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import Footer from '~/components/Footer.vue'

interface Device {
  id: number
  name: string
  icon: string
  room: string
}

interface Scene {
  id: number
  name: string
  type: string
  icon: string
  devices: Device[]
  description: string
  autoTrigger: boolean
  triggerTime: string
  triggerDays: string[]
  isActive: boolean
}

// Estado reativo
const scenes = ref<Scene[]>([])
const newScene = ref<Omit<Scene, 'id' | 'isActive'>>({
  name: '',
  type: '',
  icon: '',
  devices: [],
  description: '',
  autoTrigger: false,
  triggerTime: '',
  triggerDays: []
})

// Dispositivos disponíveis (simulados)
const availableDevices = ref<Device[]>([
  { id: 1, name: 'Lâmpada da Sala', icon: 'fas fa-lightbulb', room: 'Sala' },
  { id: 2, name: 'Ventilador do Quarto', icon: 'fas fa-fan', room: 'Quarto' },
  { id: 3, name: 'Ar Condicionado', icon: 'fas fa-snowflake', room: 'Sala' },
  { id: 4, name: 'Câmera da Entrada', icon: 'fas fa-video', room: 'Entrada' },
  { id: 5, name: 'Lâmpada do Quarto', icon: 'fas fa-lightbulb', room: 'Quarto' },
  { id: 6, name: 'Tomada Inteligente', icon: 'fas fa-plug', room: 'Cozinha' }
])

// Dias da semana
const weekDays = [
  { value: 'dom', label: 'Dom' },
  { value: 'seg', label: 'Seg' },
  { value: 'ter', label: 'Ter' },
  { value: 'qua', label: 'Qua' },
  { value: 'qui', label: 'Qui' },
  { value: 'sex', label: 'Sex' },
  { value: 'sab', label: 'Sáb' }
]

// Funções
const addScene = () => {
  if (newScene.value.name && newScene.value.type && newScene.value.icon) {
    const scene: Scene = {
      id: Date.now(),
      ...newScene.value,
      isActive: false
    }
    scenes.value.push(scene)
    
    // Limpar formulário
    newScene.value = {
      name: '',
      type: '',
      icon: '',
      devices: [],
      description: '',
      autoTrigger: false,
      triggerTime: '',
      triggerDays: []
    }
  }
}

const removeScene = (id: number) => {
  scenes.value = scenes.value.filter(scene => scene.id !== id)
}

const toggleScene = (id: number) => {
  const scene = scenes.value.find(s => s.id === id)
  if (scene) {
    scene.isActive = !scene.isActive
  }
}

const editScene = (scene: Scene) => {
  // Em uma implementação real, isso abriria um modal de edição
  console.log('Editando cena:', scene.name)
}

const getSceneTypeLabel = (type: string): string => {
  const labelMap: { [key: string]: string } = {
    'noite': 'Modo Noite',
    'festa': 'Modo Festa',
    'trabalho': 'Modo Trabalho',
    'cinema': 'Modo Cinema',
    'descanso': 'Modo Descanso',
    'economizar': 'Modo Economia',
    'seguranca': 'Modo Segurança',
    'despertar': 'Despertar',
    'sair-casa': 'Sair de Casa',
    'chegar-casa': 'Chegar em Casa'
  }
  return labelMap[type] || type
}

const formatTriggerDays = (days: string[]): string => {
  if (days.length === 7) return 'Todos os dias'
  if (days.length === 0) return 'Nenhum dia'
  
  const dayLabels = days.map(day => {
    const dayObj = weekDays.find(d => d.value === day)
    return dayObj ? dayObj.label : day
  })
  
  return dayLabels.join(', ')
}
</script>

<style scoped>
.container {
  min-height: 100vh;
  padding: 20px;
  background: linear-gradient(135deg, #fd79a8 0%, #e84393 100%);
  font-family: 'Arial', sans-serif;
}

h1 {
  text-align: center;
  color: white;
  font-size: 2.5rem;
  margin-bottom: 10px;
  text-shadow: 0 2px 4px rgba(0,0,0,0.3);
}

.subtitle {
  text-align: center;
  color: rgba(255,255,255,0.8);
  font-size: 1.1rem;
  margin-bottom: 30px;
}

.form-container {
  max-width: 700px;
  margin: 0 auto 40px;
  background: rgba(255,255,255,0.95);
  border-radius: 15px;
  padding: 30px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.2);
}

.scene-form .form-group {
  margin-bottom: 25px;
}

.scene-form label {
  display: block;
  font-weight: bold;
  color: #333;
  margin-bottom: 8px;
  font-size: 1rem;
}

.scene-form input,
.scene-form select,
.scene-form textarea {
  width: 100%;
  padding: 12px 15px;
  border: 2px solid #e1e1e1;
  border-radius: 8px;
  font-size: 1rem;
  transition: border-color 0.3s ease;
  box-sizing: border-box;
}

.scene-form input:focus,
.scene-form select:focus,
.scene-form textarea:focus {
  outline: none;
  border-color: #fd79a8;
  box-shadow: 0 0 0 3px rgba(253, 121, 168, 0.1);
}

.devices-selection {
  max-height: 200px;
  overflow-y: auto;
  border: 2px solid #e1e1e1;
  border-radius: 8px;
  padding: 15px;
  background: #f9f9f9;
}

.device-checkbox {
  display: flex;
  align-items: center;
  margin-bottom: 10px;
}

.device-checkbox input[type="checkbox"] {
  width: auto;
  margin-right: 10px;
}

.device-checkbox label {
  display: flex;
  align-items: center;
  gap: 8px;
  margin: 0;
  cursor: pointer;
  font-weight: normal;
}

.checkbox-group {
  border-top: 1px solid #e1e1e1;
  padding-top: 20px;
}

.checkbox-label {
  display: flex;
  align-items: center;
  gap: 10px;
  cursor: pointer;
  margin-bottom: 15px;
  font-weight: normal;
}

.checkbox-label input[type="checkbox"] {
  width: auto;
  margin: 0;
}

.checkmark {
  font-weight: bold;
}

.auto-trigger-options {
  margin-left: 30px;
  padding: 15px;
  background: #f8f9fa;
  border-radius: 8px;
  border-left: 4px solid #fd79a8;
}

.trigger-time {
  margin-bottom: 15px;
}

.trigger-time label {
  display: inline-block;
  margin-right: 10px;
  font-size: 0.9rem;
}

.trigger-time input {
  width: 150px;
  display: inline-block;
}

.days-selection {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-top: 8px;
}

.day-checkbox {
  display: flex;
  align-items: center;
  gap: 5px;
  font-size: 0.9rem;
  cursor: pointer;
}

.day-checkbox input[type="checkbox"] {
  width: auto;
  margin: 0;
}

.btn-primary {
  width: 100%;
  padding: 15px;
  background: linear-gradient(135deg, #fd79a8 0%, #e84393 100%);
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 1.1rem;
  font-weight: bold;
  cursor: pointer;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
}

.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(253, 121, 168, 0.3);
}

.scenes-list {
  max-width: 1200px;
  margin: 0 auto;
}

.scenes-list h2 {
  text-align: center;
  color: white;
  font-size: 2rem;
  margin-bottom: 30px;
  text-shadow: 0 2px 4px rgba(0,0,0,0.3);
}

.scenes-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
  gap: 25px;
}

.scene-card {
  background: rgba(255,255,255,0.95);
  border-radius: 15px;
  padding: 25px;
  text-align: center;
  box-shadow: 0 8px 25px rgba(0,0,0,0.1);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  position: relative;
  border: 3px solid transparent;
}

.scene-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 35px rgba(0,0,0,0.2);
}

.scene-card.active {
  border-color: #4caf50;
  background: rgba(76, 175, 80, 0.05);
}

.scene-icon {
  width: 70px;
  height: 70px;
  margin: 0 auto 15px;
  background: linear-gradient(135deg, #fd79a8 0%, #e84393 100%);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.scene-icon i {
  font-size: 32px;
  color: white;
}

.scene-card h3 {
  margin: 0 0 10px;
  color: #333;
  font-size: 1.4rem;
}

.scene-type {
  color: #fd79a8;
  font-weight: bold;
  margin: 5px 0 15px;
}

.scene-devices {
  margin: 15px 0;
}

.device-count {
  background: #e3f2fd;
  color: #1976d2;
  padding: 5px 12px;
  border-radius: 20px;
  font-size: 0.85rem;
  font-weight: bold;
  display: inline-flex;
  align-items: center;
  gap: 5px;
}

.auto-trigger-info {
  background: #fff3e0;
  color: #f57c00;
  padding: 8px 12px;
  border-radius: 8px;
  margin: 10px 0;
  font-size: 0.85rem;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 5px;
}

.scene-description {
  background: #f8f9fa;
  padding: 10px;
  border-radius: 8px;
  margin: 10px 0;
  font-size: 0.9rem;
  color: #666;
  font-style: italic;
}

.scene-actions {
  display: flex;
  gap: 10px;
  justify-content: center;
  margin-top: 20px;
}

.btn-toggle {
  flex: 1;
  padding: 10px 15px;
  border: 2px solid #ddd;
  border-radius: 8px;
  background: white;
  color: #666;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 5px;
  font-weight: bold;
}

.btn-toggle.active {
  background: #4caf50;
  color: white;
  border-color: #4caf50;
}

.btn-toggle:hover {
  background: #f5f5f5;
}

.btn-toggle.active:hover {
  background: #45a049;
}

.btn-edit {
  padding: 10px;
  background: #2196f3;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.btn-edit:hover {
  background: #1976d2;
}

.btn-remove {
  padding: 10px;
  background: #ff4757;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.btn-remove:hover {
  background: #ff3742;
}

@media (max-width: 768px) {
  .container {
    padding: 15px;
  }
  
  h1 {
    font-size: 2rem;
  }
  
  .form-container {
    padding: 20px;
  }
  
  .scenes-grid {
    grid-template-columns: 1fr;
  }
  
  .auto-trigger-options {
    margin-left: 0;
  }
  
  .days-selection {
    justify-content: center;
  }
  
  .scene-actions {
    flex-direction: column;
  }
  
  .btn-toggle {
    flex: none;
  }
}
</style>