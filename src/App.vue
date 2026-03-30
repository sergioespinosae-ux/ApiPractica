<template>
  <div id="app">
    <header class="app-header">
      <h1>🌐 Consumo de API con Vue y Axios</h1>
      <p class="subtitulo">Módulo: Desarrollo de Interfaces Interactivas con Framework Vue</p>
    </header>

    <main>
      <!-- Se importa y utiliza el componente ApiExample -->
      <ApiExample />
    </main>

    <footer class="app-footer">
      <p>Datos obtenidos desde <strong>https://dummyjson.com</strong></p>
    </footer>
  </div>
</template>

<script>
// Importación del componente ApiExample
import ApiExample from './components/ApiExample.vue'

export default {
  name: 'App',

  // Registro del componente
  components: {
    ApiExample
  }
}
</script>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  background-color: #f4f6f9;
  color: #333;
  font-family: Arial, sans-serif;
}

#app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.app-header {
  background: linear-gradient(135deg, #2c3e50, #3498db);
  color: white;
  padding: 30px 20px;
  text-align: center;
}

.app-header h1 {
  font-size: 1.6rem;
  font-weight: 700;
  letter-spacing: 0.5px;
  margin-bottom: 8px;
}

.subtitulo {
  font-size: 0.95rem;
  font-weight: 400;
  letter-spacing: 0.3px;
  opacity: 0.85;
}

main {
  flex: 1;
  padding: 30px 20px;
}

.app-footer {
  background: #2c3e50;
  color: #bdc3c7;
  text-align: center;
  padding: 15px;
  font-size: 0.85rem;
}
</style>
