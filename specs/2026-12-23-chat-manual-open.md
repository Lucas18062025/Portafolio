# SPEC — chat-manual-open — 2026-12-23

## Objetivo
El asistente Portafolio AI no debe abrirse desplegado al iniciar. Debe comenzar minimizado como launcher (imagen 2) y abrirse solo cuando el visitante lo toca.

## Causa
PR #88 agregó `openChat()` incondicional al inicializar `js/chat.js`. El HTML ya nace correcto: `#chat-widget hidden` y `#chat-toggle` visible con `aria-expanded="false"`.

## Cambios
- `js/chat.js`: quitar `openChat()` del bloque de inicialización. Conservar `messagesBox.scrollTop = 0` al inicio y en `openChat()`.
- `index.html`: cache-bust `chat.js?v=8`.
- Bump PATCH `1.4.1 -> 1.4.2` (fix visible).

## Comportamiento esperado
- Carga: solo launcher `Portafolio AI / INTERFACE` abajo a la derecha, no invasivo.
- Click en launcher: abre el panel con `scrollTop = 0`, primera tarjeta visible `01 Sobre Lucas`, orden 01..08, bajar manualmente hasta 07/08.
- Cerrar (X o Escape): vuelve al launcher.
- Conversación: `scrollToBottom()` se mantiene solo para mensajes/respuestas nuevos.

## Verificación
- Guards T1–T4, T9, T11, T12 y dry-run OK.
- `grep`: sin `openChat()` en inicialización; `chat.js?v=8` en `index.html`.
- Producción tras merge: `/` 200, `chat.js?v=8` 200, T5 7/7, T10 8/8.

## Rollback
Revertir el commit del fix y volver a `chat.js?v=7` / `1.4.1`.
