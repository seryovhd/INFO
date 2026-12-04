# Plan de Trabajo: Ciclo de Vida, Palabras Clave e Inactividad del Agente IA (`/prompts` y `/queues`)

## 1. Objetivo
Agregar control completo del ciclo de vida de la conversación del Agente IA desde `/prompts` (palabras clave para finalizar y reiniciar, mensaje de reinicio, mensaje y cierre automático por inactividad), además de simplificar la asignación de filas en `/queues` y permitir eliminar filas sin bloqueos.

---

## 2. Cambios en Base de Datos y Modelos

### Nueva migración (`backend/src/database/migrations/20261205000000-add-ai-lifecycle-and-inactivity.ts`)
- En tabla **`Prompts`**:
  - `finishKeywords` (`TEXT`, nullable): palabras separadas por coma para cerrar el ticket.
  - `restartKeywords` (`TEXT`, nullable): palabras separadas por coma para reiniciar la conversación de la IA desde 0.
  - `restartMessage` (`TEXT`, nullable): mensaje enviado al cliente cuando reinicia la IA.
  - `inactivityMessage` (`TEXT`, nullable): mensaje enviado cuando hay inactividad con el Agente IA activo.
  - `inactivityMinutes` (`INTEGER`, `allowNull: false`, `defaultValue: 0`): minutos de inactividad para cierre automático (`0` = desactivado).
- En tabla **`Tickets`**:
  - `aiInactivityNotified` (`BOOLEAN`, `allowNull: false`, `defaultValue: false`): evita enviar múltiples veces el mensaje por inactividad antes del cierre (si aplica aviso previo) y se reinicia al recibir un mensaje nuevo del cliente o al cerrar.

### Modelos
- Actualizar `Prompt.ts` y `Ticket.ts` con los nuevos atributos.

---

## 3. Cambios en Backend

1. **Simplificación de `Filas` y eliminación segura (`/prompts` y `/queues`):**
   - `CreatePromptService.ts` y `UpdatePromptService.ts`: aceptar los 5 nuevos campos y volver `queueId` **opcional** (según confirmación).
   - `DeleteQueueService.ts`: antes de `queue.destroy()`, limpiar referencias (`Prompt.update({ queueId: null }, { where: { queueId } })`) para evitar errores de clave foránea al eliminar filas.
   - `PromptController.ts`: incluir los nuevos campos en `store` y `update`.

2. **Palabras clave en tiempo real (`wbotMessageListener.ts` / `AIService.ts`):**
   - Cuando llega un mensaje del cliente y el ticket está atendido por un Agente IA (`botActive !== false`, sin Typebot activo):
     - **Finalizar (`finishKeywords`):** comparar texto normalizado (`trim().toLowerCase()`) contra la lista separada por comas (insensible a mayúsculas). Si coincide, cerrar el ticket con `UpdateTicketService` (`status: "closed"`).
     - **Reiniciar (`restartKeywords`):** comparar contra la lista separada por comas. Si coincide, actualizar el ticket con `aiResetAt: new Date()`, `aiWelcomeSent: false`, `botActive: true`, `aiInactivityNotified: false` y enviar `restartMessage` si está configurado.

3. **Cierre automático por inactividad (`AIInactivityJob` / `queues.ts` o cron cada 1 min):**
   - Evaluar tickets en estado `pending` u `open` con `botActive = true`, sin Typebot activo (`useIntegration = false`, `integrationId = null`), asociados a un Prompt con `inactivityMinutes > 0`.
   - Si el tiempo transcurrido desde el último mensaje supera el umbral configurado, enviar `inactivityMessage` (si está definido) y cerrar el ticket (`status: "closed"`).
   - Cada vez que el cliente escriba un mensaje nuevo, restablecer `aiInactivityNotified = false`.

---

## 4. Cambios en Frontend (`/prompts`)

- **`PromptModal/index.js`:**
  - Ajustar/quitar el selector de `Filas` según confirmación.
  - Agregar sección **"Control de Flujo e Inactividad (Agente IA)"** con:
    - `Palabras para finalizar ticket` (ej. `salir, finalizar`)
    - `Palabras para reiniciar el flujo` (ej. `REINICIAR`)
    - `Mensaje al reiniciar la conversación`
    - `Mensaje por inactividad`
    - `Tiempo de cierre automático por inactividad (minutos, 0 = desactivado)`

---

## 5. Verificación
- Compilar TypeScript (`npx tsc --sourceMap false`), ejecutar migración (`npx sequelize db:migrate`), reiniciar backend y verificar compilación de Webpack en frontend.
- Probar:
  1. Eliminar una fila vinculada a un Prompt en `/queues`.
  2. Enviar palabra clave de reinicio (`REINICIAR`) y confirmar que la IA responde desde 0 sin contexto previo.
  3. Enviar palabra clave de cierre (`salir`) y confirmar que el ticket pasa a `closed`.
  4. Configurar `inactivityMinutes = 1` y validar que al pasar el tiempo con la IA activa se envía el mensaje y se cierra el ticket (y con `0` no hace nada).
