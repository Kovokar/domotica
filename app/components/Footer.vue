<template>
  <footer
    v-if="isVisible"
    class="floating-footer"
    :style="{ opacity: opacityStyle }"
  >
    <ul>
      <li>
        <i class="fas fa-info-circle"></i>
        <span>Texto 1</span>
      </li>
      <li>
        <i class="fas fa-user-secret"></i>
        <span>Texto 2</span>
      </li>
      <li>
        <i class="fas fa-phone-alt"></i>
        <span>Texto 3</span>
      </li>
    </ul>
  </footer>
</template>


<style scoped>
  /* Estilo básico do footer */
  .floating-footer {
    position: fixed;
    bottom: 20px;
    left: 50%;
    transform: translateX(-50%);
    background-color: #333;
    color: white;
    border-radius: 15px;
    width: 45%;
    max-width: 300px;
    padding: 10px;
    text-align: center;
    opacity: 0; /* Inicialmente invisível */
    transition: opacity 1s ease-in-out;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.3);
  }

  .floating-footer ul {
    margin: 0;
    list-style: none;
    display: flex;
    justify-content: space-around;
    padding: 0;
  }

  .floating-footer li {
    display: flex;
    flex-direction: column;
    align-items: center;
  }

  .floating-footer i {
    font-size: 20px;
    margin-bottom: 5px;
    transition: color 0.3s ease;
  }

  .floating-footer li:hover i {
    color: #ff6347; /* Cor de hover nos ícones */
  }

  .floating-footer span {
    font-size: 12px;
    color: white;
  }

  /* Responsividade para telas pequenas */
  @media (max-width: 600px) {
    .floating-footer {
      width: 80%; /* Ajusta a largura para 80% da tela em dispositivos pequenos */
    }
  }
</style>


<script lang="ts" setup>
  import { ref, onMounted } from 'vue'

  // Variáveis reativas para controle de visibilidade e opacidade
  const isVisible = ref<boolean>(false)
  const opacityStyle = ref<number>(0)

  onMounted(() => {
    setTimeout(() => {
      isVisible.value = true
      opacityStyle.value = 1
    }, 500) // Atraso de 1 segundo para aparecer o footer
  })
</script>