# ⌨️ Implementación de IVR por Teclas (DTMF) - Modo Gateway

En este modelo, el **usuario final usa su aplicación de llamadas normal** (GSM). No necesita instalar nada. Es el teléfono del agente el que procesa la llamada y actúa como un conmutador inteligente.

---

## 📱 Arquitectura: El Agente como Gateway

```mermaid
graph LR
    Usuario[Usuario con App Normal] -- "Llamada GSM + Tonos DTMF" --> Red[Red Celular]
    Red --> MovilAgente[Móvil del Agente con App ChatFlow]
    MovilAgente -- "JSON via API" --> Backend[Backend Flask]
    Backend -- "Socket.IO" --> WebAgente[Panel Web en Computadora]
```

### 1. El Teléfono del Agente como "Cerebro"
El móvil del agente es el que realiza el trabajo pesado:
*   **Contesta**: Sin que el agente toque nada (Auto-answer).
*   **Habla**: Reproduce el menú grabado hacia el cliente.
*   **Escucha**: Identifica qué tecla pulsó el cliente en su teléfono remoto.

---

## 🛠️ Implementación Detallada

### A. Inyección de Audio (Hacia el Usuario)
Para que el usuario escuche el menú ("Presione 1..."), la App del agente debe:
1.  Poner la llamada en modo "Altavoz" de forma interna.
2.  Usar la clase `AudioManager` de Android para dirigir el flujo de audio de un archivo local hacia el canal de voz de la llamada (`STREAM_VOICE_CALL`).

### B. Captura de Tonos DTMF (Desde el Usuario)
Cuando el usuario pulsa una tecla en su móvil, el sonido llega al móvil del agente a través del altavoz de la llamada.
1.  **Captura**: La App del agente usa `AudioRecord` para escuchar ese flujo de entrada.
2.  **Filtro**: Se aplica un algoritmo de **Goertzel** (estándar para detectar frecuencias DTMF).
3.  **Resultado**: Si se detectan las frecuencias 697Hz y 1209Hz simultáneamente, la App sabe que el usuario pulsó el **"1"**.

---

## 🔗 Conexión con el Backend de Python

Una vez detectada la tecla, la App del agente notifica al servidor:

```python
# Ejemplo de endpoint en Flask para recibir el evento del IVR
@app.route("/api/ivr/input", methods=["POST"])
def ivr_input():
    data    = request.json
    call_id = data.get("call_id")
    digit   = data.get("digit")
    org_id  = data.get("org_id")
    
    if digit == "1":
        # Lógica: Notificar a todos los agentes de ventas de esa organización
        notify_agents_by_role(org_id, "sales", f"📞 Nueva llamada para Ventas!")
    
    return jsonify({"status": "received"})
```

---

## ⚠️ Consideraciones de Android

*   **Permisos**: La App del agente DEBE tener permisos de `RECORD_AUDIO` (para escuchar los tonos) y `MODIFY_AUDIO_SETTINGS`.
*   **Versión de Android**: En Android 10+, Google restringió la grabación de llamadas. Para que funcione al 100%, es recomendable que la App del agente sea la **aplicación de teléfono predeterminada** (Default Dialer). Esto le da permisos totales sobre el audio de la llamada.

---

## 🏁 Valor para el Negocio
Esta implementación permite que una pequeña empresa tenga un **conmutador profesional** sin comprar números virtuales (VoIP) ni hardware costoso. Solo necesitan un celular Android con un plan de llamadas ilimitadas y tu App.
