# 🚀 Despliegue e Infraestructura

El proyecto está diseñado para ser desplegado fácilmente en plataformas en la nube modernas.

## 🌐 Backend (Render)
- **Plataforma**: Render (Web Service)
- **Runtime**: Python 3.12+
- **Comandos**:
    - **Build**: `pip install -r requirements.txt`
    - **Start**: `gunicorn -k gevent -w 1 --bind 0.0.0.0:10000 app:app` (Nota: los workers deben ser pocos si no se usa Redis para la sincronización de sesiones).
- **Variables de Entorno**:
    - `SUPABASE_URL`, `SUPABASE_SERVICE_KEY`
    - `REDIS_URL`
    - `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`
    - `LLM_API_KEY`, `LLM_PROVIDER`
    - `SECRET_KEY`, `MASTER_SECRET`

## 🎨 Frontend (Vercel)
- **Plataforma**: Vercel / Netlify
- **Framework**: Vite (React)
- **Comando de Build**: `npm run build`
- **Directorio de Salida**: `dist`
- **Variables de Entorno**:
    - `VITE_API_URL`: URL del backend.
    - `VITE_STRIPE_PUBLIC_KEY`

## 🗄️ Base de Datos (Supabase)
- **Motor**: PostgreSQL 15+
- **Extensiones**: `pgvector` (para futuras funciones de IA), `uuid-ossp`.
- **Tablas**: Gestionadas vía migraciones SQL o el Dashboard de Supabase.

## ⚡ Caché (Redis)
- **Motor**: Redis 6.2+
- **Usado para**: Rate limiting, broker de Socket.IO, lista negra de JWT, caché de Analytics.
- **Proveedor**: Upstash o Render Redis.
