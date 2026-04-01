# 🤖 Guía de Implementación: IVR con IA para Phone Bridge

Implementar un IVR (menú interactivo) en ChatFlow sobre una red GSM tradicional requiere un flujo de trabajo de **procesamiento de audio en tiempo real**. A diferencia de los IVR antiguos de "presione 1", aquí diseñaremos un **IVR Conversacional** donde el usuario simplemente habla.

---

## 🏗️ Arquitectura del IVR en ChatFlow

El flujo se divide en 5 etapas críticas que conectan tu App móvil, tu Backend y la IA:

### 1. Detección y Auto-Respuesta (App Móvil - Flutter)
*   **Evento**: La app detecta una llamada entrante (`PHONE_STATE_RINGING`).
*   **Acción**: Si el IVR está activo para ese "Site", la app debe usar el `TelecomManager` de Android para **contestar automáticamente** la llamada.
*   **Permiso Crítico**: Necesitas `ANSWER_PHONE_CALLS` y, preferiblemente, convertir la app en el "Default Dialer" del teléfono.

### 2. Puente de Audio (WebRTC / Socket.IO)
Una vez contestada la llamada, el audio debe viajar del móvil al servidor:
*   **Captura**: La app móvil captura el audio del micrófono (la voz del cliente) y lo envía mediante un **Stream de WebRTC** al backend.
*   **Inyección**: Al mismo tiempo, el altavoz de la llamada (el oído del cliente) debe recibir el audio que envíe el servidor (la voz de la IA).

### 3. Procesamiento de Voz (Backend - Python)
Aquí es donde ocurre la magia. El backend recibe el flujo de audio y realiza tres tareas:
1.  **STT (Speech-to-Text)**: Convierte lo que dice el cliente en texto. 
    *   *Recomendación*: **OpenAI Whisper (Real-time)** o **Google Cloud Speech-to-Text**.
2.  **Lógica LLM (Cerebro)**: Envía el texto a tu motor actual (Gemini o GPT).
    *   *Prompt*: "Eres un IVR. Saluda al cliente, pregúntale qué necesita y decide si transferirlo a Ventas, Soporte o responderle tú mismo".
3.  **TTS (Text-to-Speech)**: Convierte la respuesta de la IA en audio.
    *   *Recomendación*: **ElevenLabs** (voz muy humana) o **OpenAI TTS**.

### 4. Ejecución de la Acción (Orquestador)
Si la IA decide que el cliente necesita hablar con un humano:
*   **Comando**: El backend envía un mensaje vía Socket.IO al panel web: `emit('incoming_ivr_transfer', { conv_id: '...' })`.
*   **Transferencia**: El móvil sale del modo "IVR" y entra en modo "Llamada para Agente", permitiendo que el humano tome el control en la PC.

---

## 🛠️ Herramientas Necesarias

| Capa | Herramienta / Librería | Función |
| :--- | :--- | :--- |
| **Móvil** | `flutter_webrtc` | Enviar/recibir audio de la llamada en tiempo real. |
| **Backend** | `PyAV` o `Deepgram` | Procesar el flujo de audio (streaming) de forma eficiente. |
| **IA (Voz)** | **Deepgram** (STT) + **ElevenLabs** (TTS) | Es la combinación más rápida para que no haya retrasos (latencia) en la conversación. |
| **IA (Lógica)** | **Gemini 1.5 Flash** | Por su baja latencia y bajo costo. |

---

## 📈 Fases de Desarrollo Sugeridas

### Fase 1: IVR "Dumb" (Menú de Teclas)
*   Usa tonos DTMF (tonos de marcado) para navegar. Es más fácil pero menos potente. Android permite detectar estos tonos durante una llamada.

### Fase 2: IVR "AI-First" (Voz a Voz)
*   Omitir las teclas y permitir que el usuario hable. Esto elimina la fricción y se siente mucho más profesional.

---

## ⚠️ Retos a Considerar

1.  **Latencia**: El mayor enemigo. Si la IA tarda 5 segundos en responder, el usuario colgará. Debes usar modelos "Streaming" donde el audio se empiece a reproducir mientras se está generando.
2.  **Cancelación de Eco**: Asegurarse de que el móvil no capture su propio altavoz y lo reenvíe a la IA.
3.  **Calidad GSM**: El audio de las llamadas de celular está comprimido (8kHz). La IA debe estar entrenada para entender audio de baja calidad.

---

## 🏁 Conclusión
Implementar este IVR convertirá a **ChatFlow** en un competidor directo de herramientas como **CloudTalk** o **Talkdesk**, pero con la ventaja competitiva de usar la red GSM local, lo cual es mucho más barato para tus clientes.

> [!IMPORTANT]
> **Punto de Partida**: Comienza integrando **Deepgram** en tu backend de Python. Es la API más rápida para convertir audio a texto mientras el usuario está hablando.
