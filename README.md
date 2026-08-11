# OxmanIT Backend Node.js

Backend de OxmanIT migrado desde Spring Boot a Node.js, Express y MySQL.

## Desarrollo local

1. Copia `.env.example` como `.env` y completa sus valores.
2. Instala las dependencias con `npm install`.
3. Inicia el servidor con `npm run dev`.

El servidor usa el puerto indicado por `PORT` (8080 por defecto).

## Endpoints

- `GET /health`
- `GET /api/solicitudes`
- `POST /api/solicitudes`
- `DELETE /api/solicitudes/:id`
- `GET /api/whatsapp/webhook`
- `POST /api/whatsapp/webhook`

## Estructura

- `models/`: estructura y validación de los datos.
- `controllers/`: manejo de peticiones y respuestas HTTP.
- `repositories/`: consultas SQL a MySQL.
- `routes/`: asociación entre URLs y controllers.
- `services/`: integraciones con Brevo y WhatsApp.
- `config/`: configuración de la base de datos.
