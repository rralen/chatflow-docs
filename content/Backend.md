# ⚙️ Detalles del Backend

El backend es una aplicación robusta en Python diseñada para el engagement en tiempo real y alta disponibilidad.

## 🚀 Tecnologías Core
- **Python 3.12+**: Utilizando type hints modernos y mejoras de rendimiento.
- **Flask**: Un framework web ligero y flexible.
- **Flask-SocketIO**: Fundamental para el motor de chat en tiempo real.
- **Gevent**: Modelo de trabajador asíncrono para manejar múltiples conexiones WebSocket concurrentes.

## 🧠 Motor de Bot
ChatFlow cuenta con un **Motor de Bot** único con tres modos:
1. **Keywords (Palabras Clave)**: Activa respuestas predefinidas basadas en coincidencias de entrada del usuario.
2. **LLM**: Utiliza modelos de lenguaje grandes (Gemini, DeepSeek o OpenAI) para entender y responder consultas complejas.
3. **Hybrid (Híbrido)**: Intenta primero la coincidencia por palabras clave, recurriendo al LLM si no encuentra coincidencia.

### Proveedores de LLM
- **Gemini**: Predeterminado (vía `gemini-2.0-flash`).
- **DeepSeek**: Alternativa económica y de alta calidad.
- **OpenAI**: Estándar de la industria (`gpt-4o-mini`).
- **Custom**: Cualquier endpoint compatible con OpenAI.

## 🔐 Seguridad y Autenticación
- **JWT**: Tokens para autenticación, con soporte para rotación.
- **Lista Negra (Blacklist)**: Basada en Redis para cierres de sesión inmediatos (seguro contra colisiones SHA-256).
- **WebAuthn**: Soporte para Passkeys para inicios de sesión modernos sin contraseña.
- **OAuth**: Integración con Google y GitHub.
- **API Keys**: Claves con hash SHA-256 para integraciones externas.

## 📧 Notificaciones
- **Email (SMTP)**: Cada organización puede configurar su propio servidor SMTP para enviar notificaciones desde su dominio.
- **Push (FCM)**: Integración con Firebase para notificaciones push móviles.
- **Reintentos**: Implementación R-04 con backoff exponencial para la entrega de correos.

## 📊 Motor de Analytics
- Cálculos de Tiempo de Primera Respuesta (FRT), Tiempo Promedio de Respuesta y CSAT.
- Seguimiento de visitantes en tiempo real usando Redis Sets (`visitors_online_set`).
- Métricas pre-calculadas con un TTL de caché de 30 segundos.
