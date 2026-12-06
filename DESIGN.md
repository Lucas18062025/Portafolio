# DESIGN.md — Sistema visual del Portafolio

Fuente única documental del sistema visual **vigente**. Se extrajo del CSS real
(`css/main.css`, `css/hero.css`, `css/blog.css`, `css/blog-media.css`,
`css/chat.css`, `css/404.css`, `css/legal.css`, `css/fonts.css`) el 06/12/2026:
si este documento y el CSS divergen, **manda el CSS** y se corrige este archivo
en el mismo PR.

- Documento interno: **no se publica** (ignorado vía `.assetsignore`, guard T3b;
  `/DESIGN.md` debe responder 404).
- Prosa en español (es-AR); identificadores de código en inglés, como el repo.
- Gobernanza y flujo: ver `AGENTS.md`. Gates automáticos: ver `TEST_PLAN.md`.

## 1. Principios

1. **Oscuro por defecto**: fondo `#020408` y sistema de **dos acentos**
   (`#0066FF` + `#00D4FF`). No hay tercer color de UI (el violeta del fondo es
   solo decorativo, ver §2).
2. **Color de marca, contenido**: en los botones de Conectar el borde y el fondo
   son neutros del sistema; el color de la red vive solo en el ícono y en el
   hover (borde + glow). TiendaNube es la excepción inversa: símbolo blanco
   (su navy `#2E2F5B` no se lee sobre `#020408`) y acento del sitio en el hover.
3. **Cero requests a terceros**: fuentes auto-hospedadas, íconos locales
   (subset recortado, §8) y CSP `'self'`. Nunca reintroducir Google Fonts,
   Font Awesome completo ni CDN de imágenes.
4. **Performance como restricción de diseño**: imágenes WebP con `srcset`,
   carga diferida fuera del hero, sin librerías de animación. El canvas de
   fondo es decorativo y nunca compite con el contenido (§7).
5. **Movimiento respetuoso**: todo respeta `prefers-reduced-motion` (§7).
6. **Sin desborde horizontal**: `body { overflow-x: hidden }` es red de
   seguridad, no solución — cada cambio visual se verifica con
   `scrollWidth == clientWidth` a 390 y 1440 px.

## 2. Tokens de color

Definidos en `:root` (`css/main.css`). Usar siempre la variable, nunca el literal.

| Token | Valor | Uso |
|---|---|---|
| `--bg` | `#020408` | Fondo de página |
| `--bg2` | `#060c14` | Superficies apenas elevadas |
| `--bg3` | `#080e1a` | Superficies elevadas |
| `--card-bg` | `rgba(8,14,26,.85)` | Fondo de card (con blur) |
| `--card-bg2` | `rgba(10,18,32,.95)` | Card en hover |
| `--accent` | `#0066FF` | Acento primario, foco, badges |
| `--accent2` | `#00D4FF` | Acento secundario, glows, íconos de card |
| `--text-main` | `#f0f4f8` | Texto principal |
| `--text-muted` | `#8899aa` | Texto secundario (párrafos de card) |
| `--text-subtle` | `#4a5a6a` | Terciario (`cert-meta`, footer) — decorativo, no cuerpo esencial |
| `--border` | `rgba(0,102,255,.12)` | Borde estándar de card/panel |
| `--border-bright` | `rgba(0,212,255,.18)` | Borde con énfasis (scrollbars, filetes) |
| `--glow` / `--glow2` | `rgba(0,102,255,.08)` / `rgba(0,212,255,.06)` | Halos ambientales |

**Fondo de página**: tres gradientes radiales sobre `--bg` (acento al 10 % arriba,
`--accent2` al 7 % abajo a la derecha, `rgba(123,47,255,.06)` abajo a la
izquierda). Esos tintes no habilitan colores nuevos en la UI.

**Excepciones de marca** (solo ícono + hover de Conectar): LinkedIn
`#6EC6FF` / fondo `#0A66C2`; WhatsApp `#25D366`; Gmail `#EA4335` (ícono);
Facebook `#4DA3FF` / fondo `#1877F2`; GitHub neutro `#e6edf3`; TiendaNube
símbolo `#ffffff` con hover `#0066FF`/`#00D4FF`.

El blog define su paleta espejo `--blog-*` en `css/blog.css`; el chat reutiliza
los tokens de `:root`.

## 3. Tipografía

Auto-hospedada en `css/fonts.css`: 3 familias variables (SIL OFL 1.1), subsets
`latin` + `latin-ext`, `woff2`, `font-display: swap`. Sin pedidos externos.

| Familia | Rol | Dónde |
|---|---|---|
| **Inter** | Cuerpo (`line-height: 1.6`; párrafos de card en 300) | `body`, texto largo |
| **Space Grotesk** | Titulares y display | `h1`, `h2`, `.card h3`, KPIs, header del chat |
| **JetBrains Mono** | Microcopy técnica, uppercase con tracking | botones, badges, `status-tag`, meta, footer, código |

Escala observada (no inventar pasos nuevos sin actualizar este documento):

- `h1`: `clamp(2.8rem, 6.5vw, 5.2rem)`, `letter-spacing: 3px`, `line-height: 1.0`
  (2.3rem bajo 768 px).
- `h2`: `.78rem`, uppercase, `letter-spacing: 5px`, con barra de acento `::before`
  y filete `::after` que se expande.
- `.card h3`: Space Grotesk 1.15rem/600, uppercase, `letter-spacing: 2px`;
  ícono en `--accent2` a `.9rem`.
- `.btn`: JetBrains Mono `.72rem`, uppercase, `letter-spacing: 2px`.
- `.mcp-badge`: JetBrains Mono `.7rem`, `letter-spacing: 1px`, uppercase.
- `.status-tag`: JetBrains Mono `.7rem`, `letter-spacing: 2px`, `--accent2`.
- Meta chica (`.cert-meta`, footer): `.65–.7rem` mono — reservar para datos
  secundarios, nunca para información esencial.

## 4. Layout

- **Contenedor de sección**: `max-width: 1140px`, `margin: auto`,
  `padding: 80px 20px` (55px/16px bajo 768 px). `.divider` comparte el ancho.
- **Hero**: `min-height: 70vh` (55vh en móvil), filete inferior con gradiente
  acento→secundario.
- **Grillas**: proyectos en 3 columnas desde 901 px (1 columna bajo 600 px);
  `.stack-grid` con `repeat(auto-fit, minmax(115px, 1fr))` y `gap: 18px`.
- **Conectar**: flex con wrap, centrado, `gap: 16px`; botones parejos de
  `min-width: 158px` (alto real 44 px). Entre 641 y 1080 px la fila se capa a
  `660px` para repartir 3+3 en vez de 5+1.

### Breakpoints en uso

| Corte | Dónde | Qué cambia |
|---|---|---|
| `min-width: 901px` | `main.css` | Alineación de cards de proyecto (§5) |
| `max-width: 1249/900/700/600/400px` | `hero.css` | Hero, KPIs y robot (estático en móvil) |
| `max-width: 1080px` (+ `min-width: 641px`) | `main.css` | Fila de Conectar en 3+3 |
| `max-width: 900/768/640/600px` | `main.css` | Secciones, grillas, header, media-kit |
| `max-width: 850/700/520px` | `blog.css`, `blog-media.css` | Artículos y media kit del blog |
| `max-width: 768/480px` | `chat.css` | Chat a pantalla completa en móvil |
| `prefers-reduced-motion` | todos los CSS | Apaga animaciones y scroll suave |

### Regla de alineación en cards de proyecto (≥901 px)

`.card` es grid `auto auto 1fr auto auto auto` (status, título, párrafo,
preview, badges, botones): la fila `1fr` absorbe el texto desigual y la imagen,
los badges y los botones caen en la misma Y en toda la fila. Alturas mínimas:
`.status-tag` 2.5em, `h3` 3.4em, `.tag-row` 64px. **Los badges ocupan siempre
≤2 renglones**: si un conjunto pasa a 3 líneas, se acorta el texto o se
reordenan los badges — no se toca el CSS (precedentes PR #83 y #84, medidos a
901/1024/1440 px).

## 5. Componentes

### Botones (`.btn`)

Base: `inline-flex`, `gap: 10px`, `padding: 12px 26px`, borde 1px
`rgba(0,102,255,.4)`, fondo `rgba(0,102,255,.05)`, `border-radius: 8px`, mono
uppercase. El `::before` es un gradiente acento→secundario que aparece al
hover (opacidad .2); el hover eleva `-2px` y agrega glow
`0 0 30px rgba(0,102,255,.3)`. Transición única en todo el sitio:
`.4s cubic-bezier(.165,.84,.44,1)`.

- `.btn-b`: variante neutra para cards (borde/fondo blancos al 10 %/3 %).
  En `.action-row` ocupan el ancho parejo: `flex: 1 1 0`, `min-height: 50px`,
  `.66rem` con `letter-spacing: .5px`.
- Variantes de contacto (`.btn-linkedin`, `.btn-github`, `.btn-whatsapp`,
  `.btn-gmail`, `.btn-facebook`, `.btn-tiendanube`): borde `var(--border)`,
  texto blanco, color de marca **solo en el ícono** (`<i>` de Font Awesome o el
  SVG inline de TiendaNube), `::before` con el color de marca y hover con
  borde+glow de marca a `0 0 25px …(.45)`. En Conectar se centran con
  `justify-content: center` — por eso un texto largo (TIENDANUBE, 10 letras)
  se compacta con gap/padding menores **solo en su botón**, para no ensanchar
  la fila.

### Card de proyecto (`.card`)

`div.card` con estructura fija: `.status-tag` → `h3` → `p` →
`.project-preview` → `.tag-row` → `.action-row` (GitHub + Ver despliegue).
Fondo `--card-bg` con `backdrop-filter: blur(12px)`, borde `--border`, radio
16px, `padding: 32px`; filete superior `::before` en gradiente acento2.
Hover: eleva `-8px`, fondo `--card-bg2`, sombra
`0 24px 48px rgba(0,0,0,.5)` y la imagen hace `scale(1.025)` + brillo 1.08.

- `.status-tag`: punto pulsante (`statusPulse` 2s, `--accent2` con glow 10px)
  + texto mono uppercase.
- `.project-preview`: `aspect-ratio: 16/9`, `min-height: 220px`, radio 12px,
  borde `rgba(0,212,255,.12)`, imagen `object-fit: cover`.
- `.mcp-badge` (definido en `hero.css`): mono `.7rem`, `min-height: 28px`,
  `padding: 4px 10px`, radio **4px**, borde/fondo `rgba(68,147,248,.3/.1)`,
  texto en `--accent`. `.tag-row`: flex wrap, `gap: 8px`.

### Certificados (`.cert-card`)

Misma familia visual que `.card` (radio 16px, blur 10px, hover `-8px`).
`.cert-preview` de 200px con la insignia en `object-fit: contain` y
`drop-shadow` acento; `.cert-body` con `padding: 28px` y botón anclado abajo
(`margin-top: auto`, `min-width: 215px`).

### Media-kit, blog, chat, 404/legal

- `.media-kit`: tarjeta del banner OG (`max-width: 300px`, radio 14px, blur
  12px); en móvil baja a 260px.
- Blog: cita con borde izquierdo 3px `--blog-accent2`, Space Grotesk italic
  1.2rem; meta mono `.68rem`.
- Chat (`chat.css`): glassmorphism oscuro sobre los mismos tokens; header en
  Space Grotesk, chips y controles en mono; pantalla completa bajo 768 px.
- `404.css`/`legal.css`: páginas sueltas que reutilizan paleta y mono (el
  código de error va en `--accent2` con `letter-spacing: 3px`).

### Footer y versión visible

Footer centrado, mono `.7rem` uppercase en `--text-subtle`, con filete
`::before` de 60px en `--accent2`. La versión visible (`vX.Y.Z` con
`data-version`) la estampa `scripts/stamp-version.mjs` desde `VERSION`
(guard T11) — es parte del diseño visible: nunca hardcodearla a mano en una
sola página.

## 6. Radio, borde y sombra

- **Radios**: 2px detalles/flores, 4px skip-link y badges, 8px botones y
  previews de media-kit, 12px `.project-preview`, 14px `.media-kit`, 16px
  cards y certificados, 999px píldoras/dots, 50% puntos.
- **Bordes**: 1px `var(--border)` estándar; `--border-bright` para énfasis.
- **Sombras**: glow de marca `0 0 25–30px rgba(0,102,255,.3–.45)` en hovers;
  sombra profunda solo en cards (`0 24px 48px rgba(0,0,0,.5)`); el `h1` lleva
  `text-shadow: 0 0 60px rgba(0,102,255,.15), 0 2px 4px rgba(0,0,0,.8)`.

## 7. Movimiento y fondo animado

- Entradas: `fadeDown` (.9s, con delay .4s en el `h1`); las animaciones del
  hero corren solo bajo `prefers-reduced-motion: no-preference`.
- `statusPulse` (2s) en el punto del `.status-tag`: único loop infinito del
  sistema, decorativo y chico.
- Fondo: `#bg-canvas` fijo (z-index 0, el contenido va en `.wrapper` con
  z-index 2) + grano `body::before` con SVG fractal en data-URI
  (opacidad .6, `pointer-events: none`). En móvil el robot del hero es
  estático; nada pesado ni con blur sobre el canvas en pantallas chicas.
- `@media (prefers-reduced-motion: reduce)` global: anula animaciones,
  transiciones y el scroll suave.

## 8. Iconografía e imágenes

- **Font Awesome recortado**: solo los 33 glifos que usa el sitio
  (`assets/vendor/fontawesome/css/fa-subset-33.css` + fuentes subseteadas).
  Al usar un `fa-*` nuevo, verificar primero que esté en el subset; si falta,
  regenerar con `scripts/media/fontawesome-subset.py`. Nunca cargar el paquete
  completo (era ~360 KB; hoy son ~2.2 KB de CSS + fuentes de ~3 KB).
- **Skills**: SVG locales en `assets/icons/skills/` con `<i>` de FA como
  respaldo.
- **Sociales**: `<i class="fab fa-*">` teñido por la clase del botón; excepción
  TiendaNube (SVG inline oficial en `currentColor`, sin glifo FA).
- **Proyectos**: capturas reales WebP 1280/640 con el mismo `srcset`/`sizes`
  en todas las cards, `loading="lazy"` + `decoding="async"` fuera del hero, y
  dimensiones declaradas (sin CLS). Reutilizar glifos FA ya presentes en el
  subset antes que regenerarlo.

## 9. Accesibilidad

- `:focus-visible` global: outline 2px `var(--accent)` con offset 3px; el
  skip-link aparece al recibir foco.
- Botones-ícono de Conectar con `aria-label`; íconos decorativos con
  `aria-hidden="true"`.
- Áreas táctiles: botones de Conectar de 44px de alto y `.action-row` de 50px.
- Contraste: `--text-main` es el único nivel para cuerpo esencial;
  `--text-muted` para secundarios cortos y `--text-subtle` solo para meta
  decorativa (cert-meta, footer).
- Toda animación nueva debe funcionar apagada con `prefers-reduced-motion`.

## 10. Al tocar CSS: reglas del repo (no negociables)

- **T9 cache-bust**: si cambia un `css/*.css` o `js/*.js`, bumpear el `?v=N`
  de **todas** sus referencias en HTML (ej.: `main.css` vive en `index.html`
  y `privacidad.html`). Lo exige `scripts/guards.mjs`.
- **T11 versión**: si cambia `VERSION`, correr `node scripts/stamp-version.mjs`.
- **Verificar en navegador real**: anchos 390/768/1024/1440, sin desborde
  horizontal, y captura antes/después de la sección tocada. En grillas,
  medir offsets (preview/badges/botones) en vez de confiar en la vista.
- **Paleta del preview**: el prototipo previo usa bordó/dorado — **no se
  copian** al sitio real; manda esta paleta (`#020408` + `#0066FF`/`#00D4FF`).

## 11. Do / Don't

**Do**

- Reutilizar tokens, `.btn` y la estructura de card existentes.
- Medir alineaciones en navegador a 901/1024/1440 antes de dar por bueno un fix.
- Mantener los badges en ≤2 renglones acortando texto o reordenando.
- Documentar acá todo token/componente nuevo en el mismo PR que lo introduce.

**Don't**

- No introducir colores fuera de §2 (salvo la excepción de marca de un botón),
  ni fuentes/CDN de terceros.
- No usar emojis como íconos (deuda conocida P3: migrar los existentes a FA).
- No publicar imágenes sin `width`/`height` ni sin el patrón WebP `srcset`.
- No fijar anchos que rompan una fila pareja: compactar adentro del botón
  antes que ensancharlo (precedente TIENDANUBE, PR #85).
- No dar por terminada una sección sin captura en navegador.
