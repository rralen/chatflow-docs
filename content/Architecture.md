# 🏗️ Arquitectura del Sistema

ChatFlow sigue una **Arquitectura Desacoplada** moderna con una clara separación entre el lado del cliente (Frontend), el servidor API (Backend) y las capas de datos e infraestructura.

## 🗺️ Mapa de Alto Nivel

```mermaid
graph TD
    Client[Navegador Web / PWA] <-->|HTTPS / WSS| Backend[Servidor API Flask]
    Backend <-->|SQL| DB[Supabase PostgreSQL]
    Backend <-->|TCP| Redis[Redis Caché/Cola]
    Backend -->|SMTP| Email[Servidor de Email]
    Backend -->|HTTPS| LLM[APIs de LLM: Gemini/DeepSeek/OpenAI]
    Backend -->|HTTPS| Stripe[Pagos con Stripe]
    Backend -->|HTTPS| FCM[Firebase Cloud Messaging]
```

## 🧱 Desglose de Componentes

### 1. Frontend (El Cliente)
- **Framework**: React 18 (Vite)
- **PWA**: Configurado para capacidades offline e instalación móvil.
- **Comunicación**: 
    - **REST**: Para operaciones CRUD estándar.
    - **Socket.IO**: Para actualizaciones de chat en tiempo real y sincronización de estados.

### 2. Backend (El Motor)
- **Framework**: Flask con `gevent` para alta concurrencia.
- **Tiempo Real**: Flask-SocketIO gestiona la comunicación bidireccional entre agentes y visitantes.
- **Motor de Bot**: Un motor modular que puede cambiar entre coincidencia simple de palabras clave y razonamiento avanzado con LLM.

### 3. Datos y Almacenamiento
- **DB Principal**: Supabase (PostgreSQL) maneja usuarios, organizaciones, conversaciones y configuración.
- **Caché (Redis)**:
    - **Sesión/Lista Negra de Tokens**: Para la invalidación segura de JWT.
    - **Rate Limiting**: Protege los endpoints contra abusos.
    - **Caché de Analytics**: Pre-calcula métricas para una carga más rápida del dashboard.
    - **Broker de Socket.IO**: Permite el escalado horizontal del servidor WebSocket.

### 4. Integraciones de Terceros
- **Stripe**: Gestiona suscripciones, periodos de prueba y facturación.
- **Supabase Auth**: Se integra con patrones JWT estándar y proveedores OAuth.
- **APIs de LLM**: Proporciona el "cerebro" para el bot (Gemini Flash, DeepSeek, GPT-4o-mini).
- **SMTP**: Envía notificaciones directamente desde el dominio/organización del usuario.
- **FCM**: Impulsa las notificaciones push para la aplicación móvil nativa (Flutter).
