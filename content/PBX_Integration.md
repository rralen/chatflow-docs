# 🏢 Integración con PBX: Unificando la Telefonía de Oficina

Mientras que el **Phone Bridge** conecta ChatFlow con móviles GSM, la integración con **PBX (Private Branch Exchange)** permite conectar la plataforma con la infraestructura de telefonía fija de una empresa (teléfonos de escritorio, extensiones de oficina y números VoIP).

---

## 🌟 Ventajas de la Integración

1.  **Consola Única**: Los agentes no tienen que cambiar entre un teléfono físico y la PC. Atienden chats, SMS (GSM) y llamadas de oficina (PBX) desde el mismo panel.
2.  **Transferencia Inteligente**: Puedes pasar una llamada que entró por GSM (móvil) a una extensión física de la oficina (PBX) y viceversa.
3.  **Registro Centralizado (CRM)**: Todas las llamadas, vengan de donde vengan, quedan registradas en el historial del contacto en ChatFlow.
4.  **Ahorro de Costes**: Uso de las tarifas de telefonía IP ya contratadas por la empresa.

---

## 🛠️ Escenarios de Implementación

Existen dos formas principales de conectar ChatFlow con un conmutador PBX:

### A. Integración vía SIP (Nivel: Pro / Difícil)
ChatFlow se convierte en un **Cliente SIP** o un **SIP Trunk**.
*   **Cómo funciona**: Tu backend (o un microservicio en Go) actúa como un proxy SIP que se registra en el conmutador de la empresa (ej: Asterisk).
*   **Audio**: Se usa WebRTC para llevar el audio del conmutador al navegador del agente.
*   **Dificultad**: **Alta**. Gestionar protocolos de señalización SIP y códecs de audio es complejo.

### B. Integración vía APIs/Webhooks (Nivel: Medio)
Muchos PBX modernos (3CX, FreePBX, Issabel) tienen APIs o módulos de integración.
*   **Cómo funciona**: Cuando el PBX recibe una llamada, envía un Webhook a ChatFlow: `POST /api/pbx/event { "from": "101", "to": "105" }`.
*   **Acción**: ChatFlow muestra la alerta en pantalla. Para el audio, se puede usar un "Softphone" embebido o seguir usando el teléfono físico del agente mientras la web muestra los datos del cliente.
*   **Dificultad**: **Media**. Depende de la capacidad de apertura del PBX del cliente.

---

## 🏗️ La "Sinergia Maestra": El Puente GSM-PBX

Lo más potente que podrías ofrecer es un **Puente Híbrido**:
1.  Entra una llamada al móvil GSM del agente (Phone Bridge).
2.  El agente está ocupado y pulsa "Transferir a Oficina".
3.  ChatFlow ordena al móvil GSM que realice una transferencia de llamada hacia el número de la oficina (PBX).
4.  El PBX de la oficina recibe la llamada y la distribuye según sus reglas.

---

## 📈 Análisis de Dificultad y Esfuerzo

| Tarea                                  | Esfuerzo | Herramientas                       |
| :------------------------------------- | :------: | :--------------------------------- |
| **Recibir eventos (Webhooks)**         | 🟢 Bajo  | Flask + Endpoints dedicados.       |
| **Control de llamadas AMI (Asterisk)** | 🟡 Medio | Librería `pari` para Python.       |
| **Softphone WebRTC (SIP.js)**          | 🔴 Alto  | `SIP.js` o `JsSIP` en el Frontend. |

---

## 🏁 Conclusión: ¿Cuándo implementarlo?

Esta funcionalidad es puramente **B2B (Enterprise)**. No la necesitas para pequeños negocios, pero es esencial si quieres vender ChatFlow a:
*   Centros de llamadas (Call Centers).
*   Clínicas medianas/grandes con múltiples extensiones.
*   Empresas con departamentos de soporte estructurados.

> [!TIP]
> **Recomendación**: No construyas un PBX desde cero. En su lugar, crea un **"Conector Universal de Webhooks"** que permita a los administradores de sistemas (IT) de las empresas enviar datos de sus llamadas a tu API para que aparezcan en el dashboard de ChatFlow.
