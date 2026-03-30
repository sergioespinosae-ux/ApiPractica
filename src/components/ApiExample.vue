<template>
  <div class="api-container">
    <h2>👥 Usuarios desde DummyJSON API</h2>

    <!-- Indicador de carga -->
    <div v-if="cargando" class="cargando">
      <p>⏳ Cargando usuarios...</p>
    </div>

    <!-- Mensaje de error -->
    <div v-if="error" class="error">
      <p>❌ Error: {{ error }}</p>
    </div>

    <!-- Lista de usuarios -->
    <div v-if="!cargando && !error" class="usuarios-grid">
      <div
        v-for="usuario in usuarios"
        :key="usuario.id"
        class="tarjeta-usuario"
        :class="{ expandida: usuarioExpandido === usuario.id }"
        @click="toggleExpandir(usuario.id)"
      >
        <img :src="usuario.image" :alt="usuario.firstName" class="avatar" />
        <div class="info">
          <h3>{{ usuario.firstName }} {{ usuario.lastName }}</h3>
          <p>📧 {{ usuario.email }}</p>

          <!-- Detalle expandido -->
          <div v-if="usuarioExpandido === usuario.id" class="detalle">
            <p>🎂 <strong>Edad:</strong> {{ usuario.age }} años</p>
            <p>📍 <strong>Dirección:</strong> {{ usuario.address.address }}, {{ usuario.address.city }}, {{ usuario.address.state }}</p>
            <p>🌍 <strong>País:</strong> {{ usuario.address.country }}</p>
            <p>🏷️ <strong>Rol:</strong> {{ usuario.role }}</p>
          </div>
        </div>
        <span class="icono-expandir">{{ usuarioExpandido === usuario.id ? '▲' : '▼' }}</span>
      </div>
    </div>

    <!-- Paginación -->
    <div v-if="paginacion && !cargando && !error" class="paginacion">
      <button
        class="btn-pag btn-inicio"
        :disabled="paginacion.page === 1"
        @click="cambiarPagina(1)"
      >⏮ Inicio</button>

      <button
        class="btn-pag"
        :disabled="paginacion.page === 1"
        @click="cambiarPagina(paginacion.page - 1)"
      >◀ Anterior</button>

      <span class="pag-info">
        Página {{ paginacion.page }} de {{ paginacion.total_pages }} | Total: {{ paginacion.total }} usuarios
      </span>

      <button
        class="btn-pag"
        :disabled="paginacion.page === paginacion.total_pages"
        @click="cambiarPagina(paginacion.page + 1)"
      >Siguiente ▶</button>

      <button
        class="btn-pag btn-final"
        :disabled="paginacion.page === paginacion.total_pages"
        @click="cambiarPagina(paginacion.total_pages)"
      >Final ⏭</button>
    </div>
  </div>
</template>

<script>
import axios from 'axios'

const LIMIT = 6

export default {
  name: 'ApiExample',

  data() {
    return {
      usuarios: [],
      cargando: false,
      error: null,
      paginacion: null,
      usuarioExpandido: null
    }
  },

  mounted() {
    console.log('✅ Componente montado. Iniciando petición a la API...')
    this.obtenerUsuarios(1)
  },

  methods: {
    async obtenerUsuarios(page) {
      this.cargando = true
      this.error = null
      const skip = (page - 1) * LIMIT

      try {
        console.log(`🔄 Realizando petición GET a https://dummyjson.com/users?limit=${LIMIT}&skip=${skip}`)

        const respuesta = await axios.get(`https://dummyjson.com/users?limit=${LIMIT}&skip=${skip}`)

        this.usuarios = respuesta.data.users
        const total = respuesta.data.total
        this.paginacion = {
          page,
          total_pages: Math.ceil(total / LIMIT),
          total
        }

        console.log('✅ Usuarios obtenidos correctamente:', this.usuarios)
        console.log('📊 Datos de paginación:', this.paginacion)

      } catch (err) {
        if (err.response) {
          console.error('❌ Error del servidor:', err.response.status, err.response.data)
          this.error = `Error del servidor: ${err.response.status} - ${err.response.statusText}`
        } else if (err.request) {
          console.error('❌ Sin respuesta del servidor:', err.request)
          this.error = 'No se recibió respuesta del servidor. Verifica tu conexión.'
        } else {
          console.error('❌ Error al configurar la petición:', err.message)
          this.error = `Error: ${err.message}`
        }
      } finally {
        this.cargando = false
      }
    },

    cambiarPagina(page) {
      this.usuarioExpandido = null
      window.scrollTo({ top: 0, behavior: 'smooth' })
      this.obtenerUsuarios(page)
    },

    toggleExpandir(id) {
      this.usuarioExpandido = this.usuarioExpandido === id ? null : id
    }
  }
}
</script>

<style scoped>
.api-container {
  max-width: 900px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

h2 {
  color: #2c3e50;
  text-align: center;
  margin-bottom: 30px;
  font-size: 1.8rem;
}

.cargando {
  text-align: center;
  color: #7f8c8d;
  font-size: 1.2rem;
  padding: 40px;
}

.error {
  background-color: #fdecea;
  border: 1px solid #e74c3c;
  border-radius: 8px;
  padding: 15px;
  color: #c0392b;
  margin: 20px 0;
  text-align: center;
}

.usuarios-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 20px;
  margin-top: 20px;
}

.tarjeta-usuario {
  background: #ffffff;
  border: 1px solid #e0e0e0;
  border-radius: 12px;
  padding: 20px;
  display: flex;
  align-items: flex-start;
  gap: 15px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  transition: transform 0.2s ease, box-shadow 0.2s ease;
  cursor: pointer;
  position: relative;
}

.tarjeta-usuario.expandida {
  border-color: #3498db;
  box-shadow: 0 4px 14px rgba(52, 152, 219, 0.2);
}

.tarjeta-usuario:hover {
  transform: translateY(-3px);
  box-shadow: 0 6px 16px rgba(0, 0, 0, 0.12);
}

.avatar {
  width: 65px;
  height: 65px;
  border-radius: 50%;
  object-fit: cover;
  border: 3px solid #3498db;
}

.info h3 {
  margin: 0 0 5px 0;
  color: #2c3e50;
  font-size: 1rem;
}

.info p {
  margin: 0;
  color: #7f8c8d;
  font-size: 0.875rem;
}

.detalle {
  margin-top: 12px;
  padding-top: 10px;
  border-top: 1px solid #ecf0f1;
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.detalle p {
  color: #555 !important;
  font-size: 0.85rem !important;
}

.icono-expandir {
  position: absolute;
  top: 12px;
  right: 14px;
  font-size: 0.7rem;
  color: #bdc3c7;
}

.paginacion {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 16px;
  margin-top: 25px;
  padding: 12px;
  background: #ecf0f1;
  border-radius: 8px;
  font-size: 0.9rem;
  color: #555;
  flex-wrap: wrap;
}

.pag-info {
  font-weight: 500;
}

.btn-pag {
  background: #3498db;
  color: white;
  border: none;
  border-radius: 6px;
  padding: 8px 16px;
  font-size: 0.875rem;
  cursor: pointer;
  transition: background 0.2s ease;
}

.btn-pag:hover:not(:disabled) {
  background: #2980b9;
}

.btn-pag:disabled {
  background: #bdc3c7;
  cursor: not-allowed;
}

.btn-inicio {
  background: #2c3e50;
}

.btn-inicio:hover:not(:disabled) {
  background: #1a252f;
}

.btn-final {
  background: #2c3e50;
}

.btn-final:hover:not(:disabled) {
  background: #1a252f;
}
</style>

