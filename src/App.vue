<style scoped>
.app-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 100%;
  padding: 20px;
}

.centered-title {
  text-align: center;
}

.form-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 15px;
  width: 100%;
  max-width: 400px;
  margin-bottom: 50px;
}

.field {
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.images-row {
  display: flex;
  flex-direction: row;
  justify-content: center;
  gap: 20px;
  width: 100%;
}

.image-card {
  text-align: center;
}

.image-card img {
  max-width: 450px;
  height: auto;
  display: block;
}
</style>

<template>
  <div class="app-container">
    <h1 class="centered-title">Processador de Imagens</h1>

    <div class="form-container">
      <div class="field">
        <label>Selecione a Imagem:</label>
        <input type="file" @change="onFileChange" accept="image/*" />
      </div>

      <div class="field">
        <label>Operação:</label>
        <select v-model="selectedOperation">
          <option value="binarizacao">Binarização</option>
        </select>
      </div>

      <button @click="uploadImage" :disabled="!selectedFile || loading">
        {{ loading ? 'Processando...' : 'Processar Imagem' }}
      </button>
    </div>

    <div v-if="originalUrl || resultUrl" class="images-row">
      <div v-if="originalUrl" class="image-card">
        <h3>Original</h3>
        <img :src="originalUrl" />
      </div>

      <div v-if="resultUrl" class="image-card">
        <h3>Processada</h3>
        <img :src="resultUrl" />
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import axios from 'axios';

const selectedFile = ref(null);
const selectedOperation = ref('binarizacao');
const originalUrl = ref(null);
const resultUrl = ref(null);
const loading = ref(false);

const onFileChange = (e) => {
  const file = e.target.files[0];
  if (!file) return;
  selectedFile.value = file;
  originalUrl.value = URL.createObjectURL(file);
};

const uploadImage = async () => {
  loading.value = true;
  try {
    const response = await axios.post(
      `http://localhost:8080/${selectedOperation.value}`,
      selectedFile.value,
      {
        headers: { 'Content-Type': selectedFile.value.type },
        responseType: 'blob'
      }
    );
    resultUrl.value = URL.createObjectURL(response.data);
  } catch (error) {
    console.error(error);
  } finally {
    loading.value = false;
  }
};
</script>
