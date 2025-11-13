<script setup>
import { ref, onMounted } from 'vue';


const API_URL = 'http://127.0.0.1:8000/api/robotics';


const kits = ref([]);
const selectedKitId = ref('');
const newName = ref('');
const message = ref('');
const isLoading = ref(false);
const isError = ref(false);

onMounted(async () => {
  isLoading.value = true;
  message.value = 'Cargando kits...';
  isError.value = false;

  try {
    const response = await fetch(API_URL);
    if (!response.ok) {

      throw new Error(`Error ${response.status}: No se pudo conectar a la API.`);
    }
    const data = await response.json();

    if (data.success) {
      kits.value = data.data;
      message.value = '';
    } else {
      isError.value = true;
      message.value = 'Error al cargar los kits desde la API.';
    }
  } catch (error) {
    console.error('Error en onMounted:', error);
    isError.value = true;

    message.value = `Error: ${error.message}`;
  } finally {
    isLoading.value = false;
  }
});

async function handleUpdate() {
  if (!selectedKitId.value || !newName.value) {
    isError.value = true;
    message.value = 'Por favor, selecciona un kit e ingresa un nombre.';
    return;
  }

  isLoading.value = true;
  message.value = 'Actualizando...';
  isError.value = false;

  const formData = new FormData();
  formData.append('name', newName.value);
  formData.append('_method', 'PUT'); 

  try {
    const response = await fetch(`${API_URL}/${selectedKitId.value}`, {
      method: 'POST', 
      body: formData,
      headers: {
        'Accept': 'application/json',
      },
    });

    const result = await response.json();

    if (response.ok && result.success) {
      message.value = '¡Kit actualizado exitosamente!';
      isError.value = false;

      const kitIndex = kits.value.findIndex(kit => kit.id == selectedKitId.value);
      if (kitIndex !== -1) {
        kits.value[kitIndex].name = newName.value;
      }

  
      selectedKitId.value = '';
      newName.value = '';
      
    } else {
      isError.value = true;
      const errors = result.errors ? Object.values(result.errors).join(', ') : 'Error desconocido.';
      message.value = `Error al actualizar: ${errors}`;
    }

  } catch (error) {
    console.error('Error en handleUpdate:', error);
    isError.value = true;
    message.value = `Error de red: ${error.message}`;
  } finally {
    isLoading.value = false;
  }
}
</script>

<template>
  <main class="container">
    <h1>Actualizar Kit de Robótica</h1>
    <p>
      Selecciona un kit y escribe un nuevo nombre para actualizarlo en la base de datos.
    </p>

    <form @submit.prevent="handleUpdate" class="update-form">
      
      <div class="form-group">
        <label for="kit-select">Selecciona un Kit:</label>
        <select id="kit-select" v-model="selectedKitId" :disabled="isLoading">
          <option value="" disabled>-- Elige un kit --</option>
          <option 
            v-for="kit in kits" 
            :key="kit.id" 
            :value="kit.id">
            {{ kit.name }} (ID: {{ kit.id }})
          </option>
        </select>
      </div>

      <div class="form-group">
        <label for="new-name">Nuevo Nombre:</label>
        <input 
          type="text" 
          id="new-name"
          v-model="newName" 
          placeholder="Ej. Kit Arduino Avanzado"
          :disabled="isLoading"
        />
      </div>

      <button type="submit" :disabled="isLoading">
        {{ isLoading ? 'Actualizando...' : 'Actualizar Nombre' }}
      </button>

    </form>

    <div v-if="message" class="message-box" :class="{ 'error': isError }">
      {{ message }}
    </div>
  </main>
</template>

<style scoped>

.container {
  max-width: 600px;
  margin: 40px auto;
  padding: 20px;
  background-color: #f9f9f9;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
  font-family: Arial, sans-serif;
}

h1 {
  text-align: center;
  color: #333;
}

p {
  text-align: center;
  color: #666;
  margin-bottom: 25px;
}

.update-form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.form-group {
  display: flex;
  flex-direction: column;
}

.form-group label {
  margin-bottom: 8px;
  font-weight: bold;
  color: #444;
}

input[type="text"],
select {
  padding: 12px;
  font-size: 16px;
  border: 1px solid #ccc;
  border-radius: 6px;
  transition: border-color 0.2s;
}

input[type="text"]:focus,
select:focus {
  border-color: #007bff;
  outline: none;
}

button {
  padding: 12px 15px;
  font-size: 16px;
  font-weight: bold;
  color: #fff;
  background-color: #007bff;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  transition: background-color 0.2s, transform 0.1s;
}

button:hover {
  background-color: #0056b3;
}

button:active {
  transform: scale(0.98);
}

button:disabled {
  background-color: #c0c0c0;
  cursor: not-allowed;
}

.message-box {
  margin-top: 20px;
  padding: 15px;
  border-radius: 6px;
  text-align: center;
  font-weight: bold;
  background-color: #e0f3ff;
  color: #005a9e;
  border: 1px solid #b8dfff;
}

.message-box.error {
    background-color: #ffe0e0;
    color: #9e0000;
    border: 1px solid #ffb8b8;
}
</style>