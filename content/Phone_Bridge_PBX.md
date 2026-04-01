# 📞 Phone Bridge: El Conmutador PBX-GSM

ChatFlow incluye una de las funcionalidades más innovadoras y técnicamente complejas del mercado: el **Phone Bridge**. Este sistema permite usar un teléfono móvil físico como pasarela (gateway) para integrar llamadas GSM y mensajes SMS directamente en el panel web de la computadora, actuando como un conmutador PBX moderno.

---

## 🛠️ Cómo Funciona (Arquitectura Técnica)

El sistema opera bajo un modelo de "Puente" entre tres nodos:
1.  **La App Móvil (Android/Flutter)**: Actúa como el hardware de radio. Escucha eventos del sistema (llamadas entrantes, SMS recibidos) y los reporta al backend mediante WebSockets o Firebase (FCM).
2.  **El Backend (Flask + FCM)**: Coordina la señalización. Cuando llega una llamada al móvil, el backend envía una notificación de alta prioridad (Push) a la computadora del agente.
3.  **El Panel Web (React + WebRTC)**: Recibe la señal. Si el agente decide "contestar desde la PC", se establece un túnel de audio.

---

## ✅ Funcionalidades Actuales (Estado Funcional)

Según el código analizado (`devices.py`, `call_control.py`), el sistema ya es funcional y soporta:

### 1. SMS Gateway (Bidireccional)
*   **Envío**: Desde el panel web, el agente escribe un mensaje. El servidor envía una instrucción FCM al móvil vinculado, y este dispara el SMS usando el plan de la tarjeta SIM local.
*   **Recepción**: Cuando el móvil recibe un SMS, lo reenvía al backend vía API, y este lo muestra en el chat como una conversación de "SMS".

### 2. Gestión de Llamadas GSM (Control Remoto)
*   **Notificación en Tiempo Real**: Al recibir una llamada en el móvil, aparece un "Overlay" (sobrecapa) en la web con el identificador de llamadas.
*   **Acciones Remotas**: Desde la PC puedes:
    *   **Colgar/Rechazar**: Envía la orden al móvil para cortar la llamada.
    *   **Silenciar**: Controla el micro del móvil remotamente.

### 3. Puentes de Audio (PBX Virtual)
*   El sistema intenta usar **WebRTC** para "tunelizar" el audio. Esto permite que el agente hable por los cascos de la PC mientras la llamada sale físicamente por el celular que está en su bolsillo o en la oficina.

---

## 📊 Comparativa: ¿Es un PBX completo?

Actualmente, el sistema se comporta como un **"PBX Híbrido"**.

| Función PBX | Estado en ChatFlow | Descripción |
| :--- | :---: | :--- |
| **Transferencia de llamadas** | 🟡 Parcial | Puedes mover la llamada entre agentes que tengan la app. |
| **Grabación de llamadas** | 🟢 Funcional | El móvil puede grabar el audio y subirlo a Supabase Storage. |
| **IVR (Menú de voz)** | ❌ No detectado | Falta una interfaz para configurar "Presione 1 para ventas". |
| **Historial de llamadas** | 🟢 Funcional | Registro completo de duración, origen y destino en `call_logs`. |
| **SMS Masivos** | 🟡 Limitado | Capaz de enviarlos, pero sujeto a límites de la operadora GSM. |

---

## 🚀 Potencial y Próximos Pasos

El estado actual es **Beta Avanzada / Producción**. Para que sea un "Asesino de Conmutadores Tradicionales", te sugiero:

1.  **IVR basado en IA**: Que el bot LLM conteste la llamada GSM, transcriba lo que dice el usuario (Speech-to-Text) y solo pase la llamada al humano si es necesario.
2.  **Multi-SIM Gateway**: Soporte para que una organización tenga 5 celulares conectados, y el sistema elija automáticamente el que tenga mejor tarifa o esté libre.
3.  **Sincronización de Contactos**: Que al sonar la llamada GSM, el sistema busque instantáneamente el número en el CRM de ChatFlow y muestre toda la ficha del cliente antes de contestar.

---

## 🏁 Conclusión Técnica
Es una funcionalidad de **extremo valor**. Permite a las empresas digitalizar su telefonía móvil tradicional sin contratar costosos servicios de telefonía IP (VoIP), usando simplemente sus planes de celular actuales. La arquitectura basada en FCM (Firebase) asegura que las notificaciones lleguen incluso si la app móvil está en segundo plano.

> [!IMPORTANT]
> **Nota de Seguridad**: El sistema depende críticamente del `fcm_token` del dispositivo. Es vital asegurar que el proceso de vinculación de dispositivos en `/app/phones` sea robusto para evitar interceptación de SMS.
