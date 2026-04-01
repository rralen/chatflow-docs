	# 🚀 ChatFlow: Visión General del Proyecto

ChatFlow es una plataforma integral de **Chat en Vivo y Engagement de Clientes** diseñada para empresas modernas. Combina comunicación en tiempo real, flujos de trabajo automatizados con bots (incluyendo respuestas impulsadas por LLM) y herramientas avanzadas de gestión de equipos.

## 🔗 Enlaces Rápidos
- [[Architecture|Arquitectura]]: Diseño del sistema y desglose de componentes.
- [[Backend]]: Detalles de Flask, Supabase, Redis y el motor de Bot.
- [[Frontend]]: Estructura de React, Zustand y la interfaz de usuario.
- [[Features|Características]]: Lista detallada de las capacidades de la plataforma.
- [[Plans|Planes]]: Planes de precios y límites de funciones.
- [[UseCases|Casos de Uso]]: Escenarios comunes y aplicaciones.
- [[Integrations|Integraciones]]: Conexiones con Slack, Shopify, WhatsApp y más.
- [[Shopify_DeepDive|Shopify Deep Dive]]: Integración total con e-commerce.
- [[Slack_Integration|Slack Deep Dive]]: Soporte y gestión desde canales.
- [[Business_Strategy|Opinión y Estrategia]]: Análisis del proyecto y monetización.
- [[Growth_Strategy|Primeros 100 Usuarios]]: Cómo crecer, herramientas y automatización.
- [[Hybrid_Backend|Backend Híbrido (Python + Go)]]: Análisis de escalabilidad y rendimiento.
- [[Heatmaps_Replay|Mapas de Calor y Replay]]: Experiencia de usuario y analítica avanzada.
- [[Future_Roadmap|Roadmap Futuro]]: Nuevas funcionalidades e innovación.
- [[Social_Commerce|Social Commerce]]: Ventas directas y visibilidad de carrito.
- [[Phone_Bridge_PBX|Phone Bridge]]: Conmutador PBX y SMS Gateway.
- [[PBX_Integration|Integración PBX]]: Conexión con conmutadores de oficina.
- [[IVR_Implementation|Implementación de IVR]]: Guía para crear un menú de voz con IA.
- [[IVR_DTMF_Implementation|IVR por Teclas (DTMF)]]: Guía para el menú clásico de "Presione 1".
- [[IVR_DTMF_Advantages|Ventajas y Hoja de Ruta IVR]]: Por qué elegir DTMF y cómo escalarlo.
- [[GSM_Hardware_Innovation|Innovaciones GSM y Hardware]]: Aprovechando el móvil como gateway.
- [[Dual_App_Strategy|Estrategia de Doble App]]: Agente Hub vs. Gateway Lite.
- [[MCP_Protocol|Protocolo MCP]]: Conexión con agentes de IA externos.
- [[SDK_Python|Librería Python SDK]]: Guía para desarrolladores externos.
- [[Docs_Website_Strategy|Web de Documentación]]: Obsidian como CMS dinámico.
- [[Bonus_Features|Funcionalidades Bonus]]: Ideas extra para destacar en el mercado.
- [[Enterprise_Features|Estrategia Enterprise]]: Funciones para grandes corporaciones.
- [[Deployment|Despliegue]]: Información de hosting e infraestructura.
- [[API]]: Referencia de los principales endpoints.

## 🛠️ Resumen del Stack Tecnológico

| Capa | Tecnologías |
| :--- | :--- |
| **Backend** | Python 3.12+, Flask, Flask-SocketIO (gevent) |
| **Frontend** | React 18, Vite, Zustand, React-Query, Lucide |
| **Base de Datos** | Supabase (PostgreSQL) |
| **Caché / Cola** | Redis |
| **Autenticación** | JWT, WebAuthn (Passkeys), OAuth (Google, GitHub) |
| **IA / Bot** | Gemini, DeepSeek, OpenAI (GPT-4o-mini) |
| **Pagos** | Stripe |
| **Notificaciones** | SMTP (Email), FCM (Push) |
| **Despliegue** | Render (Backend), Vercel (Frontend) |

---
*Creado el: 2026-04-01*
