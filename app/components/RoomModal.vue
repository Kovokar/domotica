<template>
  <div class="modal-overlay" @click="handleOverlayClick">
    <div class="modal" @click.stop>
      <h2 class="modal-title">Adicionar Cômodo</h2>
      
      <form @submit.prevent="$emit('submit')" class="modal-form">
        <div class="form-group">
          <label for="nome" class="form-label">Nome do cômodo:</label>
          <input
            id="nome"
            v-model="novoComodo.nome_comodo"
            type="text"
            required
            placeholder="Ex: Sala de Estar"
            class="form-input"
          />
        </div>
        
        <div class="form-group">
          <label for="descricao" class="form-label">Descrição:</label>
          <textarea
            id="descricao"
            v-model="novoComodo.descricao"
            placeholder="Descrição opcional do cômodo"
            class="form-textarea"
            rows="3"
          ></textarea>
        </div>
        
        <div class="form-row">
          <div class="form-group">
            <label for="icone" class="form-label">Ícone:</label>
            <select
              id="icone"
              v-model="novoComodo.icone"
              class="form-select"
            >
              <option value="🏠">🏠 Casa</option>
              <option value="🛏️">🛏️ Quarto</option>
              <option value="🛋️">🛋️ Sala</option>
              <option value="🍽️">🍽️ Cozinha</option>
              <option value="🚿">🚿 Banheiro</option>
              <option value="📚">📚 Escritório</option>
              <option value="🚪">🚪 Hall</option>
              <option value="🌿">🌿 Jardim</option>
            </select>
          </div>
          
          <div class="form-group">
            <label for="cor" class="form-label">Cor:</label>
            <input
              id="cor"
              v-model="novoComodo.cor"
              type="color"
              class="form-color"
            />
          </div>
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
  novoComodo: {
    nome_comodo: string
    descricao: string
    icone: string
    cor: string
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

.form-row {
  display: grid;
  grid-template-columns: 1fr auto;
  gap: 16px;
  align-items: end;
}

.form-label {
  font-size: 14px;
  font-weight: 500;
  color: #b0b0b0;
}

.form-input,
.form-textarea,
.form-select {
  padding: 12px 16px;
  border-radius: 8px;
  border: 2px solid #333;
  background: #121212;
  color: #fff;
  font-size: 16px;
  transition: border-color 0.2s ease;
  font-family: inherit;
}

.form-input:focus,
.form-textarea:focus,
.form-select:focus {
  outline: none;
  border-color: #6200ee;
}

.form-textarea {
  resize: vertical;
  min-height: 80px;
}

.form-color {
  width: 60px;
  height: 48px;
  padding: 4px;
  border-radius: 8px;
  border: 2px solid #333;
  background: #121212;
  cursor: pointer;
}

.form-color:focus {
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