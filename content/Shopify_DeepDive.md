# 🛍️ Integración Profunda con Shopify: El Motor de E-commerce

Para una tienda online, ChatFlow no debe ser solo una burbuja de chat; debe ser un **asistente de ventas con acceso total** a los datos de la tienda. Esta integración permite cerrar ventas más rápido y resolver dudas de pedidos en segundos.

---

## 🛠️ Arquitectura de la Integración

Existen dos capas de comunicación entre ChatFlow y Shopify:

### 1. Capa de Visitante (Frontend Ajax API)
El widget en la web del cliente utiliza la **Ajax API de Shopify** para obtener datos en tiempo real sin necesidad de claves secretas.
*   **Carrito en Tiempo Real**: Al cargar la página, el widget llama a `/cart.js` para saber qué hay en el carrito.
*   **Detección de Producto**: Si el usuario está en una página de producto, el widget captura el `handle` del producto para que el agente sepa qué está mirando exactamente.

### 2. Capa de Agente (Admin API / Webhooks)
El panel de ChatFlow se conecta a la **Admin API de Shopify** mediante OAuth.
*   **Ficha del Cliente**: Cuando un usuario escribe, ChatFlow busca su email en Shopify y muestra: *Total gastado (LTV)*, *Número de pedidos* y *Fecha del último pedido*.
*   **Estado de Pedidos**: El agente puede ver si el pedido `1001` está "Pagado", "Enviado" o "Entregado" sin salir del chat.

---

## 🚀 Funcionalidades de Alto Valor

### A. Recuperación de Carrito Abandonado con IA
*   **Disparador**: Si un usuario tiene >$50 en el carrito y no ha interactuado en 3 minutos.
*   **Acción**: El bot LLM envía un mensaje: *"Hola [Nombre], veo que te interesó el [Producto]. ¿Tienes alguna duda sobre la talla o el envío? Si compras en los próximos 15 min, te doy un cupón del 5%"*.

### B. Creación de Carritos desde el Chat (Draft Orders)
Si el cliente no sabe cómo comprar, el agente puede hacerlo por él:
1.  El agente busca productos en el panel lateral de Shopify dentro de ChatFlow.
2.  Crea un **"Pedido Borrador" (Draft Order)**.
3.  Envía el enlace de pago directo al chat. El cliente solo tiene que poner su tarjeta.

### C. Gestión de Devoluciones y Consultas de Envío
*   **Tracking Automático**: El bot puede responder a: *"¿Dónde está mi pedido?"* consultando el `tracking_number` en Shopify y mostrando el estado de la empresa de logística (ej: SEUR, DHL).

---

## 📋 Hoja de Ruta de Implementación

| Fase | Tarea | Dificultad |
| :--- | :--- | :--- |
| **Fase 1** | Lectura de `/cart.js` y mostrar carrito activo al agente. | 🟢 Fácil |
| **Fase 2** | OAuth para conectar la tienda y ver historial de pedidos. | 🟡 Media |
| **Fase 3** | Búsqueda de productos y envío de enlaces desde el chat. | 🟡 Media |
| **Fase 4** | Creación de cupones dinámicos vía Admin API. | 🔴 Alta |

---

## 💰 Modelo de Negocio: "ChatFlow for Shopify"

Puedes posicionar ChatFlow en la **Shopify App Store**. Esto te da acceso a millones de comerciantes.
*   **Instalación en 1-clic**: El comerciante instala la app y el widget se inyecta automáticamente en su tema de Shopify (usando `Theme App Extensions`).
*   **Pricing**: Puedes cobrar un extra por "Ventas atribuidas al chat" o una cuota fija por tienda conectada.

---

## 🏁 Conclusión: Por qué Shopify es prioridad

Shopify es el ecosistema donde los dueños de negocio **están más dispuestos a pagar**. Si demuestras que ChatFlow aumenta la tasa de conversión (CR) en un 1% o 2%, el precio de tu suscripción se vuelve insignificante para el cliente.

> [!IMPORTANT]
> **Estrategia Técnica**: Usa los **Webhooks de Shopify** (`orders/create`, `checkouts/update`) para que el dashboard de ChatFlow se actualice instantáneamente cuando ocurra una venta, permitiendo que el equipo celebre cada éxito en tiempo real.
