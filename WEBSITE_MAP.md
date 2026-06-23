# Website — Mapa de Archivos

Landing page estática (HTML + CSS vanilla, sin build step) para **Bomber Manager Pro**. 5 páginas comparten navbar, footer y `styles.css`.

---

## Lineamientos de Copy / Tono

1. **Español neutral** (no argentino) — usar conjugación de **tú**, nunca voseo. Evitar "vos", "-ás/-és/-ís" (operás, tenés, podés, sabés, querés) y reemplazar por "tú" / "operas", "tienes", "puedes", "sabes", "quieres", etc.
2. **Tono directo**, apuntando a resolver problemas y tocando la parte emocional del lector.
3. **Estructura PAS (Problema → Agitar → Solución)** aplicada según la página:

| Página | Nivel de PAS | Criterio |
|---|---|---|
| `index.html` | **PAS completo** | `#dolor` ya tiene Problema + Solución; sumar el paso **Agitar** — encarecer el costo real de no resolverlo antes de la frase de resolución |
| `comenzar.html` (`#cta-final`) | **PAS parcial** | Agitar levemente antes del cierre (ej. costo de seguir repitiendo el mismo error), sin extenderse — el resto de la página es instrucción paso a paso, no copy emocional |
| `funciones.html` | **Micro-PAS** | Por bloque: 1 línea de "problema que resuelve" + la solución, sin agitar — agitar dolor en los 7 bloques cansa y suena a venta forzada |
| `comunidad.html` | **No aplica** | Belonging / prueba social, no dolor |
| `planes.html` | **No aplica** | Manejo de objeciones de precio, no dolor emocional |

> Cuidado con afirmaciones de resultados/garantías — audiencia de traders es escéptica al hype; no prometer rentabilidad ni resultados garantizados.

---

## Archivos

| Archivo | Rol | Tamaño |
|---|---|---|
| `index.html` | Home — hero, dolor/solución, qué hace + para quién | ~198 líneas |
| `funciones.html` | Funciones — 7 bloques de características del panel | ~243 líneas |
| `comunidad.html` | Comunidad — beneficios de la comunidad + CTA Telegram | ~105 líneas |
| `planes.html` | Planes — tabla de precios, perks, FAQ de pago | ~128 líneas |
| `comenzar.html` | Comenzar — guía paso a paso (9 pasos) + FAQ + CTA final | ~205 líneas |
| `styles.css` | Hoja de estilos compartida por las 5 páginas | ~260 líneas |
| `paginaweb.md` / `paginaweb.pdf` | Copy/contenido fuente (texto de referencia, no se renderiza) | — |

No hay JS externo: cada página incluye un `<script>` inline mínimo (IntersectionObserver para `.fade-in`; `comenzar.html` agrega `toggleFaq`).

---

## Navegación común

Todas las páginas comparten la misma navbar (`index.html` → `funciones.html` → `comunidad.html` → `planes.html` → `comenzar.html`) y el mismo footer. El link activo se marca con `class="active"` en el `<li><a>` correspondiente.

CTA recurrente: botón **"Free Trial 15 días"** en la navbar y botones **"EMPEZAR 15 DÍAS GRATIS"** que apuntan a `comenzar.html`.

---

## `index.html` — Home

| Sección (`id`) | Contenido |
|---|---|
| `#hero` | Headline, subheadline, CTAs (Empezar / Telegram), social proof (MT5 · 7 módulos · 0 tarjeta · 15 días) |
| `#dolor` | "¿Te suena familiar?" — 4 pain cards + resolución |
| `#producto` | Dos columnas: "¿Qué hace?" (6 what-cards) y "¿Para quién es?" (5 profile-cards) |

---

## `funciones.html` — Funciones (7 bloques)

Cada bloque alterna layout (`feature-block` / `feature-block reverse`): columna de info (`feature-info`) + columna visual simulada (`feature-visual` con `fv-item` y dots de color).

| Bloque | Título | Resumen |
|---|---|---|
| 01 | Ejecución Ultrarrápida | Botonera BUY/SELL/CLOSE, atajos de teclado, líneas arrastrables, Market/Limit/Stop |
| 02 | Gestión de Riesgo Inteligente | Lotaje automático, riesgo en $/%/lotes, Break Even, Trailing Stop, PnL visible |
| 03 | Modo PropFirm | Bloqueo preventivo de drawdown, días mínimos, consistencia, Smart Risk; logos FTMO/Bullfy/The5ers/Custom |
| 04 | Copy Trading Local | Master → Slaves en tiempo real, Modo Espejo/Independiente, cierres replicados, sin servidores externos |
| 05 | Indicadores Integrados | FVG automáticos, BOS/ChoCH en 6 TF, línea 50% FVG, medias móviles |
| 06 | Panel de Control Visual | Reloj NY, timer de vela, spread, PnL, compatible Mac/Retina |
| 07 | Plan de Trading | Límite de pérdida diaria, volumen máximo, riesgo por operación, restricción por tipo de orden |

---

## `comunidad.html` — Comunidad

| Sección (`id`) | Contenido |
|---|---|
| `#comunidad` | Grid de 2 columnas: lista de 5 `community-item` (traders en vivo, sesiones FVG Scalping, soporte directo, tutoriales, actualizaciones) + `community-cta-box` con botón "Unirme a la comunidad" (Telegram) |

---

## `planes.html` — Planes / Precios

| Sección (`id`) | Contenido |
|---|---|
| `#precios` | Badge de 15 días gratis · `plans-grid` con 4 `plan-card` (1 Mes, 3 Meses, 6 Meses [destacado "Más popular"], 12 Meses) · `pricing-perks` (4 perks: Crypto/PayPal, activación instantánea, tiempo acumulable, licencia portable) · CTAs finales |

Precios sincronizados con `LICENSE_PLANS` de [Bomber69/main.py](../Bomber69/main.py#L61): precio Cripto como número principal + nota `.plan-paypal` con el precio PayPal (más caro por comisiones). El `%` de ahorro en 3M/6M/1Y se calcula contra pagar mes a mes a $20.

| Plan | Cripto | PayPal | Ahorro vs. mensual |
|---|---|---|---|
| 1 Mes | $20 | $24 | — |
| 3 Meses | $49 | $59 | 18% |
| 6 Meses | $89 | $99 | 26% |
| 12 Meses | $169 | $189 | 30% |

> No se muestra la licencia "De por vida" ($500 en `LICENSE_PLANS["LIFE"]`) — se omitió a pedido explícito, no se ofrece en la web por ahora.

---

## `comenzar.html` — Cómo empezar

Flujo de 9 pasos divididos en 2 fases (`steps-phase`), más FAQ y CTA final.

| Fase | Pasos |
|---|---|
| Paso 1 — Activar prueba gratis | 1. Entrar al bot de Telegram · 2. Clic en "Activar prueba gratis" · 3. Ingresar cuenta MT5 · 4. 15 días activados ✅ · 5. Clic en "Descargar Bomber" · 6. Seguir playlist del tutorial |
| Ya instalado — aprovechá todo | 7. Unirse a la comunidad · 8. Clic en "Operativa en Vivo" (Zoom privado, solo licencias activas) · 9. Soporte (responde el desarrollador) |

`#faq` — 5 preguntas (plataforma, PropFirms, programación, Copy Trading Local, prueba gratis) con acordeón vía `toggleFaq()`.

`#cta-final` — CTA de cierre ("Conseguir mi licencia" / "Hablar por Telegram").

---

## `styles.css` — Sistema de diseño

**Paleta (`:root`):** fondo `--bg #0a0a0a` (secciones pares usan `--bg2`), acento naranja `--accent #ff6b00` → `--accent2 #ffaa00` (gradiente), texto `--text #f0f0f0`, muted `--muted #888`.

| Bloque de estilos | Qué cubre |
|---|---|
| Navbar | Fixed, blur, `nav-toggle` hamburguesa para mobile |
| Utilities | `.container` (max 1140px), `.section-tag`, `.section-title`, `.section-sub` |
| `.fade-in` | Animación de entrada con `IntersectionObserver` + clases `.delay-1`...`.delay-7` |
| Buttons | `.btn-primary` (naranja), `.btn-outline`, `.btn-ghost`, `.btn-telegram` (azul), tamaños `.btn-sm`/`.btn-lg` |
| Hero | `#hero`, `.hero-badge`, `.hero-h1`, `.hero-social-proof` |
| Pain / Qué hace | `.pain-grid`, `.what-grid`, `.producto-cols` (2 columnas en index) |
| Features | `.feature-block` (+ `.reverse` con `direction: rtl` trick), `.feature-visual` (mock de UI con `fv-item`/`fv-dot`) |
| Para quién | `.profiles-grid`, `.profile-card` |
| Comunidad | `.community-grid`, `.community-cta-box` |
| Precios | `.plans-grid`, `.plan-card` (+ `.featured`), `.pricing-perks` |
| FAQ | `.faq-list`, `.faq-item.open` (acordeón vía `max-height`) |
| Steps (Comenzar) | `.steps-grid` (línea conectora con `::before`), `.step-card` (+ `.milestone`/`.milestone-green`/`.milestone-blue`), `.step-badge` (+ variantes de color) |
| Responsive | Breakpoints en `900px` (grid producto/steps), `768px` (nav mobile, feature-block a 1 columna), `520px` y `480px` (CTAs apilados) |

---

## Guía rápida: ¿dónde está X?

| Si preguntas sobre... | Busca en |
|---|---|
| Hero / headline principal | `index.html` → `#hero` |
| Lista de las 7 funciones | `funciones.html` → bloques 01–07 |
| Precios y planes | `planes.html` → `.plans-grid` |
| Pasos de onboarding | `comenzar.html` → `#como-empezar` |
| FAQ | `comenzar.html` → `#faq` (la versión corta también está en `planes.html`'s perks y en `paginaweb.md` Sección 6) |
| Copy del producto (texto fuente) | `paginaweb.md` |
| Estilos de un componente visual | `styles.css` → buscar el comentario `/── NOMBRE ──/` correspondiente |
| Animación fade-in al hacer scroll | `styles.css` → `.fade-in` + `<script>` al final de cada HTML |
| Menú mobile (hamburguesa) | `styles.css` → `.nav-toggle` / `.nav-links.open`; HTML → `onclick` en `navbar` |
