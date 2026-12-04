# 🚀 Clezapp PRO v3.8.0

Plataforma omnicanal de alto rendimiento diseñada para máxima velocidad, estabilidad y productividad en la atención de equipos.

### 💎 ¿Por qué elegir Clezapp PRO? (Beneficios Clave)
* ⚡ **Velocidad y Respuesta Instantánea (0ms):** Fluidez absoluta a 60 FPS sin pantallas bloqueantes de espera; cada clic, cambio de chat y mensaje enviado responde de inmediato.
* 👥 **Atención en Equipo sin Colisiones:** Múltiples agentes atendiendo desde uno o varios números de WhatsApp de forma ordenada, con asignación inteligente por colas y roles.
* 💰 **Ahorro Masivo de Recursos:** Consumo ultraligero de CPU y hasta un 99% de ahorro en ancho de banda con compresión inteligente, garantizando estabilidad 24/7 en servidores económicos.
* 🔒 **Privacidad y Control Total:** Toda tu información, conversaciones y base de datos residen en tu propia infraestructura, sin tarifas por mensaje ni intermediarios.
* 🤖 **Automatización con Tacto Humano:** Chatbots y flujos interactivos para respuestas frecuentes, con transición transparente y modo silencio para una atención 100% personalizada.

### 🌟 Novedades Destacadas
* 🧠 **Agente de IA Multi-Proveedor (`/prompts`):** Soporte nativo para **Google Gemini (`gemini-3.5-flash-lite`), OpenAI, DeepSeek, Groq y OpenRouter**, con botón **Probar IA**, transcripción de notas de voz, base de conocimiento editable y **sincronización automática externa desde URL (`.md` / `.txt`)** cada 5 minutos con respaldo local y botón **Sincronizar ahora**.
* 🤝 **Control Híbrido Bot ↔ Humano en Vivo:** Interruptor **Bot | Humano** en cada ticket con transición automática al aceptar o responder manualmente, reactivación inteligente al devolver tickets a *Esperando*, mensajes personalizados de bienvenida/salida (`{{nombre}}`) y convivencia fluida con **Typebot**.
* 📝 **Notas Internas Automáticas y Banners Adaptativos:** Resúmenes internos en tiempo real (`🔒🤖: ...`) visibles en el chat y en la vista previa (*Espiar*), con cierre individual (`X`), botón **Ocultar todo ✕**, diseño compacto para móviles y limpieza automática al cerrar el ticket.
* ⏱️ **Ciclo de Vida e Inactividad Configurable:** Palabras clave insensibles a mayúsculas/minúsculas (separadas por coma) para finalizar o reiniciar conversaciones desde cero tanto en Agentes IA como en Typebot, reinicio híbrido de contexto al cerrar y cierre automático por inactividad con aviso previo.
* 🔐 **Blindaje de Sesiones y Recepción Continua 24/7:** Persistencia completa de llaves criptográficas de WhatsApp y guardado inmediato antes de microcortes, eliminando desincronizaciones al reconectar y garantizando que ningún mensaje entrante se pierda.
* 📲 **Conexión y QR Siempre Vigentes:** Detección en vivo de la versión oficial de WhatsApp Web, evitando bloqueos al vincular nuevas líneas o reconectar tras actualizaciones de Meta.
* 📞 **Autovalidación de Números y Prefijo Inteligente:** Verificación directa contra WhatsApp y normalización automática del código de país cuando el cliente escribe solo su número local, evitando contactos duplicados.
* ✏️ **Mensajes Editados en Vivo (0ms):** Soporte bidireccional (Baileys y Evolution API) con actualización instantánea en pantalla y base de datos sin recargar (`(Editado HH:mm)`).
* 🪪 **Resolución Inteligente LID/JID:** Detección de identificadores de privacidad de WhatsApp (`@lid`) y auto-fusión en segundo plano con el número real.
* 📝 **Borradores Persistentes (Drafts):** Conservación automática de textos no enviados al cambiar de chat o pulsar F5, con indicador visual `Borrador: [texto]` en la lista de tickets.

### 🛡️ Rendimiento y Estabilidad
* **Tolerancia a Fallos en Tiempo Real:** Reconexión progresiva segura, canales en vivo compatibles con identificadores numéricos y UUID, y protección ante reinicios de caché para no interrumpir la entrada de mensajes.
* **Alternancia Instantánea de Chats (SWR) y Despacho Optimista:** Apertura y envío inmediato en 0ms sin pantallas bloqueantes de carga.
* **Miniaturas Ultraligeras (~12 KB):** Ahorro del 99% de ancho de banda en imágenes, audios, videos y stickers en el historial; descarga en HD bajo demanda.
* **Base de Datos de Alta Eficiencia:** Paginación continua por cursor, índices compuestos y consultas ejecutadas en menos de 10ms.
* **Protección Anti-Saturación:** Descarte inmediato de mensajes masivos en grupos para resguardar memoria y CPU.

### 💼 Herramientas Integradas
* 🗂️ **Bandeja Omnicanal y Kanban:** Gestión por estados (Atendiendo, Esperando, Finalizados), colas y etiquetas.
* 💬 **Respuestas Rápidas Flotantes y Búsqueda Avanzada:** Acceso rápido estilo WhatsApp Web por relevancia (con o sin `/`) y búsqueda de etiquetas sin distinción de mayúsculas.
* 📱 **Diseño 100% Adaptativo:** Interfaz optimizada para móviles, tablets y escritorio.
* 🔐 **Seguridad Corporativa:** Autenticación de dos factores (2FA), roles granulares y control de accesos.
