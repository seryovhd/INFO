# 🤖 Plan de Trabajo: Agente de IA Multi-Proveedor, Control Bot/Humano y Convivencia con Typebot

**Proyecto:** Clezapp PRO  
**Estado:** Planificación aprobada y reglas cerradas (listo para implementar)  
**Objetivo:** Integrar un Agente de IA configurable con soporte multi-proveedor (OpenAI, Google Gemini, DeepSeek, Groq, OpenRouter), mensajes personalizados de bienvenida y salida, control visual **Bot / Humano** dentro de cada chat, **Notas Internas** en el timeline y convivencia fluida con **Typebot**.

---

## ✅ Reglas de Negocio Confirmadas
1. **Bienvenida de la IA (`1B`):** El mensaje personalizado de bienvenida (`welcomeMessage`) se envía cuando el cliente envía su primer mensaje ya estando dentro de la cola con IA (si `sendWelcomeMessage = true` y `aiWelcomeSent = false`).
2. **Salida hacia Humano (`2B`):** El mensaje personalizado de salida (`handoffMessage`) se envía siempre que el chat pase de **Bot → Humano** (tanto si transfiere la IA, si se cambia manualmente el switch a **Humano**, o si un asesor escribe su primer mensaje manual mientras el bot estaba activo), siempre que `sendHandoffMessage = true`.
3. **Reconectar Bot:** Reactiva al **Agente de IA** de la cola actual **sin repetir** el mensaje de bienvenida.
4. **Estado y Cola al pasar a Humano:** El ticket se mantiene en la **misma cola** (Ventas/Soporte) y permanece en **Esperando (`pending`)** si ningún asesor lo había tomado aún, dejando visible la Nota Interna.
5. **Canal:** Implementación enfocada en conexiones **Baileys** (`PRINCIPAL`, `SOPORTE 1`, `SOPORTE 2`).

---

## 🧭 Arquitectura General del Flujo Híbrido

```text
[Cliente escribe por WhatsApp]
        │
        ▼
1. Typebot (VPS Externo) -> Atiende menú inicial cerrado (1, 2, 3...)
        │
        └── Al elegir Ventas / Soporte -> Envía gatillo silencioso: #{"queueId": ID_COLA}
                │
                ▼
2. Clezapp apaga Typebot en el ticket y lo asigna a la Cola destino
   • Si el Prompt tiene "Enviar mensaje de bienvenida" activo -> Envía bienvenida personalizada
                │
                ▼
3. Agente de IA (mientras el switch del chat esté en "Bot", sin importar si está en Esperando o Atendiendo)
   • Lee historial cronológico real + instrucciones + conocimiento
   • Responde texto y notas de voz
   • Puede generar Notas Internas automáticas en amarillo con resumen del prospecto
   • Si detecta cierre o necesidad de asesor -> Transfiere a Humano
                │
                ▼
4. Atención Humana (Switch en "Humano" o respuesta manual de un agente)
   • Si el Prompt tiene "Enviar mensaje de salida" activo -> Envía aviso personalizado al cliente
   • El Agente de IA se pausa en ese chat
   • Aparece el banner: "Atención Humana: El bot se ha retirado de este chat" + botón [Reconectar Bot]
```

---

## 📋 Fases de Implementación

### Fase 1: Base de Datos y Modelos (Backend)
1. **Migración y actualización del modelo `Prompt`:**
   * `provider` (`STRING`, default `"openai"`): `"openai"` | `"gemini"` | `"deepseek"` | `"groq"` | `"openrouter"`.
   * `model` (`STRING`): Modelo seleccionado según proveedor (ej. `gemini-2.5-flash`, `gpt-4o-mini`, `deepseek-chat`, `llama-3.3-70b-versatile`).
   * `activationKeywords` (`TEXT`, nullable): Palabras clave o códigos opcionales para activar al agente.
   * `sendWelcomeMessage` (`BOOLEAN`, default `false`): Interruptor para activar/desactivar el mensaje de bienvenida de la IA.
   * `welcomeMessage` (`TEXT`, nullable): Texto personalizado enviado cuando el chat ingresa a la IA.
   * `sendHandoffMessage` (`BOOLEAN`, default `false`): Interruptor para activar/desactivar el mensaje de salida.
   * `handoffMessage` (`TEXT`, nullable): Texto personalizado enviado al cliente cuando el agente humano toma el control.
   * `knowledgeBase` (`TEXT`, nullable): Información complementaria (catálogo, medios de pago, preguntas frecuentes).
2. **Migración y actualización del modelo `Ticket`:**
   * `botActive` (`BOOLEAN`, default `true`): Control explícito por conversación para el selector **Bot / Humano**, independiente de si el ticket está en estado `pending` (Esperando) o `open` (Atendiendo).
   * `aiWelcomeSent` (`BOOLEAN`, default `false`): Evita repetir el mensaje de bienvenida de la IA más de una vez por sesión/ingreso.

---

### Fase 2: Motor Unificado de IA y Mensajes Personalizados (Backend)
1. **Crear servicio unificado `AIService.ts`:**
   * Reemplazar la lógica duplicada e inconsistente entre `OpenAiService.ts` y `wbotMessageListener.ts` (`handleOpenAi` / `handleDeepSeek`).
   * Conectar de forma uniforme a los 5 proveedores compatibles con Chat Completions:
     * **Google Gemini** (`gemini-2.5-flash`, `gemini-2.5-pro`) — con soporte gratuito en Google AI Studio y audio nativo.
     * **OpenAI** (`gpt-4o-mini`, `gpt-4o`) — con transcripción Whisper.
     * **DeepSeek** (`deepseek-chat`, `deepseek-reasoner`).
     * **Groq** (`llama-3.3-70b-versatile`, `llama-3.1-8b-instant`) — con capa gratuita ultrarrápida.
     * **OpenRouter** (modelos `:free` y comerciales).
2. **Correcciones críticas al motor actual:**
   * Corregir orden cronológico del historial de mensajes (`ASC` o `.reverse()`) para que la IA entienda el contexto completo (incluyendo lo respondido en Typebot).
   * Completar el envío real de la respuesta cuando el cliente envía notas de voz (audio).
   * Soportar correctamente destinatarios con `@lid` en las respuestas de la IA.
3. **Mensajes personalizados de Bienvenida y Salida:**
   * **Entrada a IA:** Al transferirse desde Typebot (`#{"queueId": X}`) o iniciar atención de IA en una cola con `sendWelcomeMessage = true` y `aiWelcomeSent = false`, enviar `welcomeMessage` (soportando variables como `{{nombre}}`) y marcar `aiWelcomeSent = true`.
   * **Salida hacia Humano:** Cuando un asesor cambie el switch a **Humano** o tome el chat manualmente desde estado **Bot**, si `sendHandoffMessage = true`, enviar `handoffMessage` al cliente por WhatsApp y registrarlo en el historial del ticket.
4. **Acciones internas inteligentes de la IA:**
   * Interceptar etiquetas internas en la respuesta (ocultas para el cliente) para:
     * `[NOTA_INTERNA: ...]` → Guardar automáticamente una `TicketNote` en el chat.
     * `[PASAR_HUMANO]` → Cambiar `botActive = false`, disparar `handoffMessage` (si está activo) y notificar por Socket.io.

---

### Fase 3: Control Bot / Humano y Notas Internas en Tiempo Real (Backend + Sockets)
1. **Endpoint de control por chat (`PUT /tickets/:ticketId/bot-mode`):**
   * Permite cambiar `botActive` (`true` = Bot / `false` = Humano).
   * Si pasa de **Bot → Humano**, dispara el mensaje de salida personalizado (si está habilitado en el Prompt de la cola/conexión) y emite actualización por Socket.io.
   * Si pulsa **Reconectar Bot** (`Humano → Bot`), reactiva `botActive = true` para que la IA o Typebot continúe atendiendo desde el siguiente mensaje.
2. **Pausa automática al intervenir un agente:**
   * Si un asesor envía un mensaje manual por Clezapp mientras `botActive === true`, cambiar automáticamente el ticket a **Humano** (`botActive = false`), evitando que el bot responda encima del asesor.
3. **Eventos en vivo para Notas Internas:**
   * Emitir evento Socket.io al crear una `TicketNote` (manual o por IA) para que aparezca al instante en el chat sin recargar.

---

### Fase 4: Interfaz de Usuario (Frontend)
1. **Módulo Prompts (`PromptModal` en `/prompts`):**
   * **Selector de Proveedor de IA:** OpenAI, Google Gemini, DeepSeek, Groq, OpenRouter.
   * **Selector dinámico de Modelo** según el proveedor elegido + campo `API Key`.
   * **Sección Mensajes Personalizados:**
     * Switch **"Enviar mensaje de bienvenida al ingresar a IA"** + campo de texto `welcomeMessage`.
     * Switch **"Enviar mensaje de salida al pasar a Humano"** + campo de texto `handoffMessage`.
   * **Campo de Palabras Clave / Códigos de activación** (opcional) y caja de **Base de conocimiento / Información del negocio** (cuentas de pago, precios, políticas).
   * Botón de **"Probar conexión"** para validar la API Key antes de guardar.
2. **Cabecera del Chat (`TicketHeader` / `Ticket`):**
   * Interruptor visual **`🤖 Bot | 👤 Humano`** junto al selector de estado del ticket.
   * Banner informativo amarillo cuando esté en modo Humano:  
     *"👤 Atención Humana: El bot se ha retirado de este chat."* + botón **`Reconectar Bot`**.
3. **Notas Internas en el Timeline (`MessagesList` + `MessageInputCustom`):**
   * Renderizar las `TicketNotes` intercaladas cronológicamente dentro del hilo del chat con tarjeta amarilla (*"🔒 Nota Interna • Autor"*).
   * Selector rápido en el cuadro inferior para alternar entre **Responder al cliente** y **Nota Interna**.

---

### Fase 5: Verificación y Despliegue
1. Ejecutar migraciones Sequelize en local y validar con la auditoría de esquema.
2. Probar el flujo completo en entorno local:
   * Prueba 1: Typebot menú `1, 2, 3...` → `#{"queueId": X}` → Mensaje de bienvenida IA → Respuestas con Gemini Free Tier.
   * Prueba 2: Cambio a **Humano** → Envío automático del mensaje de salida personalizado → Pausa del bot.
   * Prueba 3: Creación de **Nota Interna** automática y manual visible en el chat → Clic en **Reconectar Bot**.
3. Compilar backend y frontend, actualizar `LogLauncher.md`, crear commit y desplegar al VPS con `./setup` (opción `[2]`).
