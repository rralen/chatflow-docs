# 🐍 ChatFlow Python SDK: Guía de Desarrollo

Crear un SDK (Software Development Kit) oficial en Python transformará **ChatFlow** de una aplicación aislada a una **plataforma para desarrolladores**. Esto permitirá que otros programadores automaticen envíos de SMS, gestionen llamadas y consulten analíticas desde sus propios scripts.

---

## 🏗️ Filosofía de la Librería

La librería se llamará `chatflow-python` y su objetivo es ser:
1.  **Idiomática**: Que se sienta como Python puro (uso de `f-strings`, excepciones claras, `typing`).
2.  **Síncrona y Asíncrona**: Soporte para scripts simples y para frameworks modernos como FastAPI (usando `httpx` y `asyncio`).
3.  **Basada en Módulos**: Dividida por las áreas clave de tu sistema.

---

## 🛠️ Funcionalidades Principales del SDK

### 1. Gestión de Mensajería (Chat & SMS)
Permitirá enviar mensajes de texto o archivos a través de los sitios configurados en ChatFlow.
*   `client.messages.send(site_id, visitor_id, text="Hola!")`
*   `client.sms.send(phone_id, to="+34600000000", text="Tu código es 1234")`

### 2. Control de Phone Bridge (Llamadas)
Integración con el sistema GSM que ya tienes funcionando.
*   `client.calls.list(limit=10)`: Obtener el historial de llamadas del móvil.
*   `client.calls.reject(call_id)`: Colgar una llamada entrante de forma remota.

### 3. CRM y Contactos
Acceso a la base de datos de visitantes de la organización.
*   `client.contacts.create(name="Juan", email="juan@example.com")`
*   `client.contacts.get_by_email("juan@example.com")`

### 4. Analíticas en Tiempo Real
Extracción de datos para crear dashboards personalizados.
*   `client.analytics.get_summary(site_id="all")`

---

## 💻 Ejemplo de Uso (Cómo lo vería el programador)

```python
from chatflow import ChatFlow

# Inicialización con API Key
cf = ChatFlow(api_key="tu_api_key_aqui")

# Enviar un SMS a través del móvil del agente automáticamente
response = cf.sms.send(
    phone_id="uuid-del-dispositivo",
    to="+34611223344",
    text="Hola! Tu pedido ha salido del almacén."
)

if response.status == "sent":
    print("✅ SMS enviado con éxito")

# Escuchar nuevos mensajes (usando decoradores)
@cf.on_message
def handle_new_chat(message):
    print(f"Nuevo mensaje de {message.visitor_name}: {message.text}")
```

---

## 🌐 Gestión de Webhooks (Escuchar Eventos)

El SDK debe facilitar la recepción de eventos de ChatFlow (ej. "nueva llamada recibida").
*   **Servidor de Webhooks Integrado**: Una utilidad para levantar un servidor rápido que reciba los eventos y los procese.
*   **Verificación de Firma**: Seguridad para asegurar que los datos vienen de tu servidor y no de un impostor.

---

## 📈 Hoja de Ruta para el Desarrollo

### Fase 1: El Core
*   Configurar la autenticación vía `X-API-Key` (que ya tienes en `app.py`).
*   Implementar los wrappers básicos de la API REST usando `requests` o `httpx`.

### Fase 2: Distribución
*   Publicar en **PyPI** (`pip install chatflow`).
*   Crear documentación automática usando **Sphinx** o **MkDocs**.

### Fase 3: Funciones Avanzadas
*   Soporte para **Streaming** de eventos vía Socket.IO directamente en el SDK.
*   Integración con **LangChain** para que ChatFlow pueda ser usado como una "herramienta" por otros agentes de IA.

---

## 🏁 Conclusión: El Valor del Ecosistema

Al ofrecer un SDK, multiplicas el valor de ChatFlow. Un programador no solo te paga por la interfaz web, sino por la **infraestructura de telefonía y mensajería** que has construido. Se convierte en una alternativa a Twilio pero mucho más fácil de usar y con una interfaz visual ya lista.

> [!TIP]
> **Estrategia de Lanzamiento**: Crea un repositorio en GitHub llamado `chatflow-python` con ejemplos claros. Muchos programadores descubren herramientas buscando librerías en GitHub.
