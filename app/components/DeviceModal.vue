<template>
  <div class="modal-overlay" @click="handleOverlayClick">
    <div class="modal" @click.stop>
      <h2 class="modal-title">Adicionar Dispositivo</h2>
      
      <form @submit.prevent="$emit('submit')" class="modal-form">
        <div class="form-group">
          <label for="nome" class="form-label">Nome do dispositivo:</label>
          <input
            id="nome"
            v-model="novoDispositivo.nome_dispositivo"
            type="text"
            required
            placeholder="Ex: Luz de Leitura"
            class="form-input"
          />
        </div>
        
        <div class="form-group">
          <label for="comodo" class="form-label">ID do cômodo:</label>
          <input
            id="comodo"
            v-model.number="novoDispositivo.id_comodo"
            type="number"
            required
            min="1"
            placeholder="Ex: 2"
            class="form-input"
          />
        </div>
        
        <div class="modal-actions">
          <button type="submit" class="btn-primary">Adicionar</button>
          <button type="button" @click="$emit('close')" class="btn-secondary">
            Cancelar
          </button>
        </div>
      </form>
    </div>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  novoDispositivo: {
    nome_dispositivo: string
    id_comodo: number
  }
}>()

const emit = defineEmits<{
  close: []
  submit: []
}>()

function handleOverlayClick() {
  emit('close')
}
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.7);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 50;
  padding: 20px;
}

.modal {
  background: #1e1e1e;
  padding: 32px;
  border-radius: 16px;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.8);
  min-width: 320px;
  max-width: 500px;
  width: 100%;
}

.modal-title {
  margin: 0 0 24px 0;
  font-size: 24px;
  font-weight: 600;
  color: #bb86fc;
}

.modal-form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.form-label {
  font-size: 14px;
  font-weight: 500;
  color: #b0b0b0;
}

.form-input,
.form-select {
  padding: 12px 16px;
  border-radius: 8px;
  border: 2px solid #333;
  background: #121212;
  color: #fff;
  font-size: 16px;
  transition: border-color 0.2s ease;
}

.form-input:focus,
.form-select:focus {
  outline: none;
  border-color: #6200ee;
}

.modal-actions {
  display: flex;
  gap: 12px;
  justify-content: flex-end;
  margin-top: 8px;
}

.btn-primary,
.btn-secondary {
  padding: 12px 24px;
  border: none;
  border-radius: 8px;
  font-weight: 600;
  font-size: 14px;
  cursor: pointer;
  transition: all 0.2s ease;
}

.btn-primary {
  background: #6200ee;
  color: #fff;
}

.btn-primary:hover {
  background: #7c4dff;
  transform: translateY(-1px);
}

.btn-secondary {
  background: #333;
  color: #b0b0b0;
}

.btn-secondary:hover {
  background: #444;
  color: #fff;
}
</style>