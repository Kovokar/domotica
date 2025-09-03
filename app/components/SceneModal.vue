<template>
  <div class="modal-overlay" @click="handleOverlayClick">
    <div class="modal" @click.stop>
      <h2 class="modal-title">Criar Nova Cena</h2>
      
      <form @submit.prevent="$emit('submit')" class="modal-form">
        <div class="form-group">
          <label for="nome" class="form-label">Nome da cena:</label>
          <input
            id="nome"
            v-model="novaCena.nome_cena"
            type="text"
            required
            placeholder="Ex: Modo Cinema, Hora de Dormir"
            class="form-input"
          />
        </div>
        
        <div class="info-box">
          <div class="info-icon">💡</div>
          <div class="info-text">
            <strong>Próximo passo:</strong> Após criar a cena, você poderá adicionar ações e configurar os dispositivos que serão controlados.
          </div>
        </div>
        
        <div class="modal-actions">
          <button type="submit" class="btn-primary">Criar Cena</button>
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
  novaCena: {
    nome_cena: string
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

.form-input {
  padding: 12px 16px;
  border-radius: 8px;
  border: 2px solid #333;
  background: #121212;
  color: #fff;
  font-size: 16px;
  transition: border-color 0.2s ease;
}

.form-input:focus {
  outline: none;
  border-color: #6200ee;
}

.info-box {
  display: flex;
  gap: 12px;
  padding: 16px;
  background: rgba(98, 0, 238, 0.1);
  border: 1px solid rgba(98, 0, 238, 0.3);
  border-radius: 8px;
}

.info-icon {
  font-size: 20px;
  flex-shrink: 0;
}

.info-text {
  font-size: 14px;
  color: #b0b0b0;
  line-height: 1.5;
}

.info-text strong {
  color: #bb86fc;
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