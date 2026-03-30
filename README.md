# api-practica

Proyecto Vue 3 – Actividad N°2: Consumo de Datos desde una API

## Descripción

Aplicación Vue 3 que consume la API pública de **DummyJSON** (`https://dummyjson.com`) utilizando **Axios** para obtener y mostrar una lista de usuarios en tarjetas con avatar, nombre y email. Incluye manejo de estados de carga y errores.

## Características

- 🔄 Petición GET a la API al montar el componente (`mounted`)
- ⏳ Indicador de carga mientras se obtienen los datos
- ❌ Manejo de errores con mensajes descriptivos
- 📋 Visualización de usuarios en grilla responsiva con tarjetas
- 🖱️ Click en tarjeta expande detalles del usuario: edad, dirección y rol
- 📊 Paginación completa con botones: ⏮ Inicio, ◀ Anterior, Siguiente ▶, Final ⏭

## Instalación y ejecución

```bash
# Instalar dependencias
npm install

# Ejecutar en modo desarrollo
npm run serve

# Compilar para producción
npm run build
```

## Estructura del proyecto

```
api-practica/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   └── ApiExample.vue   ← Componente principal que consume la API
│   ├── App.vue              ← Componente raíz
│   └── main.js              ← Punto de entrada
├── babel.config.js
├── package.json
└── vue.config.js
```

## Tecnologías utilizadas

| Tecnología | Versión | Uso |
|---|---|---|
| Vue 3 | ^3.2.13 | Framework frontend (Options API) |
| Axios | ^1.6.0 | Peticiones HTTP |
| DummyJSON API | — | Fuente de datos de usuarios |

## API utilizada

**DummyJSON** — `https://dummyjson.com/users?limit=6&skip=0`

- ✅ Gratuita y sin autenticación
- ✅ Devuelve usuarios con `firstName`, `lastName`, `email`, `image`, `age`, `address` y `role`
- ✅ Soporta paginación con `limit` y `skip`

## Notas

- Se configuró `vue.config.js` con `chainWebpack` para evitar el conflicto de webpack donde `html-webpack-plugin` y `copy-webpack-plugin` emitían `index.html` al mismo destino en la carpeta `dist/`.
