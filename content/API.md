# 📡 Referencia de la API

La API de ChatFlow es un servicio RESTful que usa JSON para la comunicación y JWT para la autenticación.

## 🔐 Autenticación
La mayoría de los endpoints requieren un token `Bearer` en el encabezado `Authorization`.
- **Login**: `POST /api/auth/login`
- **Registro**: `POST /api/auth/register`
- **Refrescar Token**: `POST /api/auth/refresh`
- **Mi Perfil**: `GET /api/auth/me`

## 🏢 Organización y Planes
- **Obtener Org**: `GET /api/org`
- **Actualizar Settings**: `PATCH /api/org/settings`
- **Info del Plan**: `GET /api/org/plan-info`
- **Probar SMTP**: `POST /api/org/smtp/test`

## 💬 Conversaciones (vía Socket.IO)
Mientras que el CRUD es por REST, los eventos en tiempo real usan Socket.IO:
- **Evento**: `new_message` - Recibido cuando llega un nuevo mensaje.
- **Evento**: `agent_status` - Actualizaciones sobre la disponibilidad de los agentes.

## 🤖 Gestión de Bots
- **Reglas del Bot**: Gestionadas a través del objeto `site`.
- **Modos del Bot**: `keywords`, `llm`, `hybrid`.

## 📈 Analytics
- **Estadísticas Globales**: `GET /api/analytics`
- **Estadísticas por Sitio**: `GET /api/analytics?site_id=...`

## 🛠️ Interno / Admin
- **Aplicar Plan Custom**: `POST /api/billing/apply-custom-plan` (Requiere `MASTER_SECRET`).
- **Recargar Planes**: `POST /api/admin/plans/reload`

---
*Para la documentación completa, consulta `project/backend/static/api_documentation.yaml`.*
