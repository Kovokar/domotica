<template>
  <div class="scene-card" :class="{ active: cena.ativo }">
    <div class="scene-header">
      <div class="scene-info" @click="$emit('click')">
        <div class="scene-icon">🎬</div>
        <div class="scene-details">
          <h3 class="scene-name">{{ cena.nome_cena }}</h3>
          <p class="scene-actions-count">
            {{ cena.acoes.length }} {{ cena.acoes.length === 1 ? 'ação' : 'ações' }}
          </p>
        </div>
      </div>
      
      <div class="scene-controls">
        <button 
          @click.stop="$emit('toggle')"
          class="toggle-button"
          :class="{ active: cena.ativo }"
          :title="cena.ativo ? 'Desativar cena' : 'Ativar cena'"
        >
          {{ cena.ativo ? '✓' : '○' }}
        </button>
      </div>
    </div>
    
    <div class="scene-preview">
      <div v-if="cena.acoes.length === 0" class="no-actions">
        Nenhuma ação configurada
      </div>
      <div v-else class="actions-preview">
        <div 
          v-for="(acao, index) in previewActions"
          :key="acao.id_acao"
          class="action-preview"
        >
          <div class="action-time">{{ formatTime(acao.intervalo_segundos) }}</div>
          <div class="action-device">
            {{ acao.dispositivo.nome_dispositivo }}
          </div>
          <div class="action-state" :class="stateClass(acao.dispositivo.estado_desejado)">
            {{ acao.dispositivo.estado_desejado ? 'ON' : 'OFF' }}
          </div>
        </div>
        <div v-if="cena.acoes.length > 3" class="more-actions">
          +{{ cena.acoes.length - 3 }} mais...
        </div>
      </div>
    </div>
    
    <div class="scene-footer">
      <button 
        @click.stop="$emit('execute')"
        class="execute-button"
        :disabled="!cena.ativo || cena.acoes.length === 0"
      >
        ▶ Executar
      </button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'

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

const props = defineProps<{
  cena: Cena
}>()

defineEmits<{
  click: []
  toggle: []
  execute: []
}>()

const previewActions = computed(() => 
  props.cena.acoes.slice(0, 3).sort((a, b) => a.intervalo_segundos - b.intervalo_segundos)
)

function formatTime(seconds: number): string {
  if (seconds === 0) return 'Imediato'
  if (seconds < 60) return `${seconds}s`
  const minutes = Math.floor(seconds / 60)
  const remainingSeconds = seconds % 60
  if (remainingSeconds === 0) return `${minutes}min`
  return `${minutes}min ${remainingSeconds}s`
}

function stateClass(estado: boolean): string {
  return estado ? 'state-on' : 'state-off'
}
</script>

<style scoped>
.scene-card {
  background-color: #1e1e1e;
  border-radius: 16px;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.5);
  border: 2px solid #333;
  overflow: hidden;
  transition: all 0.3s ease;
  cursor: pointer;
}

.scene-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 16px rgba(0, 0, 0, 0.7);
}

.scene-card.active {
  border-color: #00e676;
  box-shadow: 0 4px 8px rgba(0, 230, 118, 0.3);
}

.scene-header {
  padding: 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid #333;
}

.scene-info {
  display: flex;
  align-items: center;
  gap: 16px;
  flex: 1;
}

.scene-icon {
  font-size: 32px;
}

.scene-details {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.scene-name {
  font-size: 18px;
  font-weight: 600;
  color: #ffffff;
  margin: 0;
}

.scene-actions-count {
  font-size: 14px;
  color: #b0b0b0;
  margin: 0;
}

.scene-controls {
  display: flex;
  gap: 8px;
}

.toggle-button {
  width: 40px;
  height: 40px;
  border: none;
  border-radius: 50%;
  background: #333;
  color: #b0b0b0;
  font-size: 16px;
  font-weight: bold;
  cursor: pointer;
  transition: all 0.2s ease;
}

.toggle-button:hover {
  background: #444;
  color: #fff;
}

.toggle-button.active {
  background: #00e676;
  color: #000;
}

.scene-preview {
  padding: 16px 20px;
  min-height: 120px;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.no-actions {
  text-align: center;
  color: #666;
  font-style: italic;
  padding: 20px 0;
}

.actions-preview {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.action-preview {
  display: grid;
  grid-template-columns: auto 1fr auto;
  gap: 12px;
  align-items: center;
  padding: 8px 12px;
  background: #252525;
  border-radius: 8px;
}

.action-time {
  font-size: 12px;
  color: #bb86fc;
  font-weight: 500;
  min-width: 60px;
}

.action-device {
  font-size: 14px;
  color: #fff;
  font-weight: 500;
}

.action-state {
  font-size: 12px;
  font-weight: bold;
  padding: 2px 8px;
  border-radius: 12px;
}

.state-on {
  color: #00e676;
  background: rgba(0, 230, 118, 0.1);
}

.state-off {
  color: #f44336;
  background: rgba(244, 67, 54, 0.1);
}

.more-actions {
  text-align: center;
  color: #666;
  font-size: 12px;
  margin-top: 4px;
}

.scene-footer {
  padding: 16px 20px;
  border-top: 1px solid #333;
}

.execute-button {
  width: 100%;
  padding: 12px;
  border: none;
  border-radius: 8px;
  background: #6200ee;
  color: #fff;
  font-weight: 600;
  font-size: 14px;
  cursor: pointer;
  transition: all 0.2s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
}

.execute-button:hover:not(:disabled) {
  background: #7c4dff;
  transform: translateY(-1px);
}

.execute-button:disabled {
  background: #333;
  color: #666;
  cursor: not-allowed;
}
</style>