# SPEC — chat-auto-open — 2026-12-22

## Objetivo
Hacer que Portafolio AI se abra automáticamente al cargar el sitio, en el primer plano, sin exigir al visitante hacer scroll hasta el launcher ni presionarlo.

## Alcance
- `js/chat.js`: ejecutar `openChat()` después de inicializar controles.
- `index.html`: cache-bust de `js/chat.js?v=6`.
- Mantener `openChat()` y `closeChat()` existentes.
- Mantener el comportamiento responsive y el botón launcher para reabrir después de minimizar.

## Comportamiento
- Carga inicial: panel visible y abierto.
- Minimizar: panel cerrado y launcher visible.
- Reabrir: clic en el launcher.
- Recarga: el panel vuelve a abrirse automáticamente.

## No-objetivos
- No cambiar el diseño del widget.
- No cambiar respuestas, prompts ni endpoints.
- No crear persistencia local adicional.

## Verificación
- `T9` valida `chat.js?v=6`.
- Pre-flight T1–T4, T9, T11 y T12 pasa.
- Producción verifica el panel abierto desde el primer render.

## Rollback
Revertir el commit del cambio y volver a cache-bust anterior.
