<template>
  <div class="container">
    <h1>Adicionar Cômodos</h1>
    <p class="subtitle">Configure os cômodos da sua casa para organizar seus dispositivos</p>
    
    <div class="form-container">
      <form @submit.prevent="addRoom" class="room-form">
        <div class="form-group">
          <label for="roomName">Nome do Cômodo</label>
          <input 
            v-model="newRoom.name" 
            type="text" 
            id="roomName" 
            placeholder="Ex: Sala de Estar"
            required
          />
        </div>
        
        <div class="form-group">
          <label for="roomType">Tipo de Cômodo</label>
          <select v-model="newRoom.type" id="roomType" required>
            <option value="">Selecione o tipo</option>
            <option value="sala">Sala</option>
            <option value="quarto">Quarto</option>
            <option value="cozinha">Cozinha</option>
            <option value="banheiro">Banheiro</option>
            <option value="escritorio">Escritório</option>
            <option value="garagem">Garagem</option>
            <option value="area-externa">Área Externa</option>
            <option value="lavanderia">Lavanderia</option>
            <option value="despensa">Despensa</option>
            <option value="varanda">Varanda</option>
            <option value="sotao">Sótão</option>
            <option value="porao">Porão</option>
          </select>
        </div>
        
        <div class="form-group">
          <label for="roomFloor">Andar</label>
          <select v-model="newRoom.floor" id="roomFloor" required>
            <option value="">Selecione o andar</option>
            <option value="terreo">Térreo</option>
            <option value="primeiro">1º Andar</option>
            <option value="segundo">2º Andar</option>
            <option value="terceiro">3º Andar</option>
            <option value="sotao">Sótão</option>
            <option value="porao">Porão</option>
          </select>
        </div>
        
        <div class="form-group">
          <label for="roomDescription">Descrição (Opcional)</label>
          <textarea 
            v-model="newRoom.description" 
            id="roomDescription" 
            placeholder="Adicione uma descrição para o cômodo"
            rows="3"
          ></textarea>
        </div>
        
        <button type="submit" class="btn-primary">
          <i class="fas fa-home"></i>
          Adicionar Cômodo
        </button>
      </form>
    </div>
    
    <div v-if="rooms.length > 0" class="rooms-list">
      <h2>Cômodos Cadastrados</h2>
      <div class="rooms-grid">
        <div 
          v-for="room in rooms" 
          :key="room.id" 
          class="room-card"
        >
          <div class="room-icon">
            <i :class="getRoomIcon(room.type)"></i>
          </div>
          <h3>{{ room.name }}</h3>
          <p class="room-type">{{ getRoomTypeLabel(room.type) }}</p>
          <p class="room-floor">{{ getRoomFloorLabel(room.floor) }}</p>
          <div v-if="room.description" class="room-description">
            {{ room.description }}
          </div>
          <div class="room-stats">
            <span class="device-count">
              <i class="fas fa-plug"></i>
              {{ getDeviceCount(room.name) }} dispositivos
            </span>
          </div>
          <button @click="removeRoom(room.id)" class="btn-remove">
            <i class="fas fa-trash"></i>
          </button>
        </div>
      </div>
    </div>
    
    <Footer/>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import Footer from '~/components/Footer.vue'

interface Room {
  id: number
  name: string
  type: string
  floor: string
  description: string
}

// Estado reativo
const rooms = ref<Room[]>([])
const newRoom = ref<Omit<Room, 'id'>>({
  name: '',
  type: '',
  floor: '',
  description: ''
})

// Funções
const addRoom = () => {
  if (newRoom.value.name && newRoom.value.type && newRoom.value.floor) {
    const room: Room = {
      id: Date.now(),
      ...newRoom.value
    }
    rooms.value.push(room)
    
    // Limpar formulário
    newRoom.value = {
      name: '',
      type: '',
      floor: '',
      description: ''
    }
  }
}

const removeRoom = (id: number) => {
  rooms.value = rooms.value.filter(room => room.id !== id)
}

const getRoomIcon = (type: string): string => {
  const iconMap: { [key: string]: string } = {
    'sala': 'fas fa-couch',
    'quarto': 'fas fa-bed',
    'cozinha': 'fas fa-utensils',
    'banheiro': 'fas fa-bath',
    'escritorio': 'fas fa-desktop',
    'garagem': 'fas fa-car',
    'area-externa': 'fas fa-tree',
    'lavanderia': 'fas fa-tshirt',
    'despensa': 'fas fa-warehouse',
    'varanda': 'fas fa-sun',
    'sotao': 'fas fa-home',
    'porao': 'fas fa-home'
  }
  return iconMap[type] || 'fas fa-door-open'
}

const getRoomTypeLabel = (type: string): string => {
  const labelMap: { [key: string]: string } = {
    'sala': 'Sala',
    'quarto': 'Quarto',
    'cozinha': 'Cozinha',
    'banheiro': 'Banheiro',
    'escritorio': 'Escritório',
    'garagem': 'Garagem',
    'area-externa': 'Área Externa',
    'lavanderia': 'Lavanderia',
    'despensa': 'Despensa',
    'varanda': 'Varanda',
    'sotao': 'Sótão',
    'porao': 'Porão'
  }
  return labelMap[type] || type
}

const getRoomFloorLabel = (floor: string): string => {
  const labelMap: { [key: string]: string } = {
    'terreo': 'Térreo',
    'primeiro': '1º Andar',
    'segundo': '2º Andar',
    'terceiro': '3º Andar',
    'sotao': 'Sótão',
    'porao': 'Porão'
  }
  return labelMap[floor] || floor
}

// Simulação de contagem de dispositivos (pode ser integrado com a página de dispositivos)
const getDeviceCount = (roomName: string): number => {
  // Em um cenário real, isso seria obtido de um store/estado global
  return Math.floor(Math.random() * 5)
}
</script>

<style scoped>
.container {
  min-height: 100vh;
  padding: 20px;
  background: linear-gradient(135deg, #74b9ff 0%, #0984e3 100%);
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
  max-width: 600px;
  margin: 0 auto 40px;
  background: rgba(255,255,255,0.95);
  border-radius: 15px;
  padding: 30px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.2);
}

.room-form .form-group {
  margin-bottom: 20px;
}

.room-form label {
  display: block;
  font-weight: bold;
  color: #333;
  margin-bottom: 8px;
  font-size: 1rem;
}

.room-form input,
.room-form select,
.room-form textarea {
  width: 100%;
  padding: 12px 15px;
  border: 2px solid #e1e1e1;
  border-radius: 8px;
  font-size: 1rem;
  transition: border-color 0.3s ease;
  box-sizing: border-box;
}

.room-form input:focus,
.room-form select:focus,
.room-form textarea:focus {
  outline: none;
  border-color: #74b9ff;
  box-shadow: 0 0 0 3px rgba(116, 185, 255, 0.1);
}

.btn-primary {
  width: 100%;
  padding: 15px;
  background: linear-gradient(135deg, #74b9ff 0%, #0984e3 100%);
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
  box-shadow: 0 8px 25px rgba(116, 185, 255, 0.3);
}

.rooms-list {
  max-width: 1200px;
  margin: 0 auto;
}

.rooms-list h2 {
  text-align: center;
  color: white;
  font-size: 2rem;
  margin-bottom: 30px;
  text-shadow: 0 2px 4px rgba(0,0,0,0.3);
}

.rooms-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 20px;
}

.room-card {
  background: rgba(255,255,255,0.95);
  border-radius: 15px;
  padding: 25px;
  text-align: center;
  box-shadow: 0 8px 25px rgba(0,0,0,0.1);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  position: relative;
}

.room-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 35px rgba(0,0,0,0.2);
}

.room-icon {
  width: 60px;
  height: 60px;
  margin: 0 auto 15px;
  background: linear-gradient(135deg, #74b9ff 0%, #0984e3 100%);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.room-icon i {
  font-size: 28px;
  color: white;
}

.room-card h3 {
  margin: 0 0 10px;
  color: #333;
  font-size: 1.3rem;
}

.room-type {
  color: #74b9ff;
  font-weight: bold;
  margin: 5px 0;
}

.room-floor {
  color: #666;
  margin: 5px 0;
  font-size: 0.9rem;
}

.room-description {
  background: #f8f9fa;
  padding: 10px;
  border-radius: 8px;
  margin: 10px 0;
  font-size: 0.9rem;
  color: #666;
  font-style: italic;
}

.room-stats {
  margin-top: 15px;
  padding-top: 15px;
  border-top: 1px solid #e1e1e1;
}

.device-count {
  background: #e3f2fd;
  color: #1976d2;
  padding: 5px 12px;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: bold;
  display: inline-flex;
  align-items: center;
  gap: 5px;
}

.btn-remove {
  position: absolute;
  top: 10px;
  right: 10px;
  background: #ff4757;
  color: white;
  border: none;
  border-radius: 50%;
  width: 35px;
  height: 35px;
  cursor: pointer;
  transition: background-color 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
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
  
  .rooms-grid {
    grid-template-columns: 1fr;
  }
}
</style>