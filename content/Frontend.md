# 🎨 Detalles del Frontend

El frontend es una SPA (Single Page Application) moderna construida para ofrecer velocidad y una experiencia de usuario fluida.

## 🚀 Tecnologías Core
- **React 18**: Biblioteca de UI basada en componentes.
- **Vite**: Herramienta de compilación de alto rendimiento.
- **Zustand**: Gestión de estado ligera (Organización, Auth).
- **React Query**: Gestión del estado del servidor (caché, sincronización).
- **Socket.IO Client**: Actualizaciones en tiempo real para la bandeja de entrada y el dashboard.

## 🧩 Componentes Clave
- **Inbox (Bandeja de Entrada)**: El lugar de trabajo principal de los agentes. Incluye indicadores de escritura en tiempo real, recibos de lectura y archivos adjuntos.
- **Dashboard (Tablero)**: Visión general de alto nivel de las métricas (conversaciones, visitantes, agentes).
- **Configurador de Widget**: Un editor visual para personalizar el widget de chat (colores, logo, eslogan).
- **Gestión de Sitios**: Interfaz para gestionar múltiples dominios desde una sola organización.

## 🗺️ Mapa de Rutas
| Ruta | Página | Acceso |
| :--- | :--- | :--- |
| `/` | Landing | Público |
| `/login` / `/register` | Auth | Público |
| `/app` | Dashboard | Autenticado |
| `/app/inbox` | Chat en Tiempo Real | Agente+ |
| `/app/sites` | Gestión de Widgets | Admin |
| `/app/team` | Gestión de Usuarios | Admin |
| `/app/analytics` | Informes | Admin/Manager |
| `/app/billing` | Facturación Stripe | Admin |
| `/app/phones` | Gestión de Dispositivos| Todos |
| `/app/contacts` | CRM | Todos |
| `/app/appointments` | Gestión de Citas | Todos |

## 💅 Estilo y UX
- **Vanilla CSS**: Variables CSS optimizadas para tematización (soporte para modo claro/oscuro).
- **Framer Motion**: Transiciones suaves y elementos interactivos.
- **Lucide Icons**: Iconografía consistente en toda la aplicación.
- **PWA**: Manifiesto offline y service worker para una sensación de "App nativa".
