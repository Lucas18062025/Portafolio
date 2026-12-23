# SPEC — chat-start-at-top — 2026-12-22

## Objetivo
Al abrir automáticamente Portafolio AI, el contenido inicial debe comenzar por `01 Sobre Lucas` y mostrar las tarjetas en el orden `01` a `08`. El visitante debe desplazarse manualmente hasta `07 ONE-PAGER` y `08 DESCARGAR CV`.

## Causa
`openChat()` llamaba a `scrollToBottom()`, desplazando el contenedor al final al abrir el widget.

## Cambios
- `js/chat.js`: reemplazar el scroll al fondo de `openChat()` por `messagesBox.scrollTop = 0`.
- `js/chat.js`: reforzar el scroll inicial a `0` tras inicializar el widget.
- `index.html`: cache-bust `chat.js?v=7`.
- Mantener `scrollToBottom()` para conversaciones y respuestas enviadas.

## Verificación
- Al cargar: el asistente abre con `scrollTop === 0`.
- La primera tarjeta visible es `01 Sobre Lucas`.
- Las tarjetas siguen 01, 02, 03, 04, 05, 06, 07, 08.
- T9 valida el cache-bust nuevo.

## Rollback
Restaurar `openChat()` a `scrollToBottom()` y `chat.js?v=6`.
