# UX — Decisiones del brief 2: bloque de respuesta con citas interactivas (CCv2)

> **Hecho entero, en JS plano, sin build y sin CSS contra Streamlit.** Un Custom Component v2 por
> turno pinta el view-model `answer_view`: los `[n]` son chips que seleccionan su cláusula en el
> panel de fuentes **sin rerun**, el verbatim se formatea sin cambiar una palabra, «≈» va en su chip
> y se copia con referencias. La puerta de salida, en `UX-uat-2.md`.

---

## 1. Arquitectura

- `frontend/components/answer/`: `__init__.py` (registra `st.components.v2.component` una vez, al
  importar, y expone `render_answer(view, key)`), `answer.js` y `answer.css`. **Sin framework ni
  build:** el DOM se construye con `createElement` y `textContent` (~250 líneas). No hizo falta
  nada más.
- **Seguridad:** la API de CCv2 avisa de que el HTML y el JS de un componente no se sanean. Por eso el
  componente **nunca** usa `innerHTML` con datos: respuesta, verbatim y cabeceras entran como texto.
  No registra HTML: el script crea su propio nodo de montaje en la primera llamada, así no depende
  de que el HTML esté puesto cuando corre.
- **El componente no decide nada.** `presentation.answer_view(message, is_dev)` devuelve los bloques
  de la respuesta (ya partidos en *runs* de texto, negrita y chip, con su tooltip y su «≈»), las
  tarjetas de las dos listas con el verbatim ya formateado, el título «In context, not cited (N)»,
  las citas no colocadas y el texto a copiar. El JS solo pinta, gestiona la selección y copia.
- **No devuelve nada a Python.** Ni selección ni «copiado»: Python no lo necesita. Cero
  `setStateValue` / `setTriggerValue`, así que un clic **no puede** provocar un rerun.
- **Estado en el navegador:** la selección de cada turno se guarda en un `Map` del módulo por su
  `key` (`answer-<índice del turno>`), y al repintarse tras un rerun el turno conserva su cláusula
  seleccionada (sin abrir la hoja en estrecho).
- **Tema:** solo `var(--st-…)` (`--st-font`, `--st-code-font`, `--st-primary-color`,
  `--st-text-color`, `--st-background-color`, `--st-secondary-background-color`,
  `--st-border-color`, `--st-base-radius` y la paleta `--st-{blue,orange,red,violet,gray}-…`), que
  cruzan el shadow root. **Ni una regla por modo**: el oscuro sale solo.

## 2. Por decisión

| # | Qué se hizo | Nota |
|---|---|---|
| A1 | `answer` se tokeniza en los bloques que compuso el servidor (`\n\n`): encabezado `**…**`, lista `- `, bloque de hueco y párrafo; cada `[n]` con cita → chip. **No se recompone desde `statements`**. Test: todo carácter no blanco de `answer` se pinta, en orden | Un `[n]` sin cita se pinta como texto y va a `unmatched_refs` (0 en los 11 fixtures) |
| A2 | Hover / foco → tooltip CSS `estándar · cláusula · autoridad`. Clic → la tarjeta se marca y el panel hace scroll **dentro de sí** (`scrollTop`), con un destello; la página no se mueve | Tooltip CSS propio, no `title` (que tarda ~1 s y no se ve con teclado) |
| A3 | Container query sobre el propio componente: **≥ 820 px de bloque** → 60/40 lado a lado, panel *sticky* con `max-height` y scroll propio; más estrecho, apilados | **Desviación:** el brief decía ≥ 1100 px de *ventana*. Se mide el ancho del bloque porque es lo que cuenta: a 1440 px con la sidebar abierta el bloque mide ~950 px y cabe; a 1100 px con la sidebar abierta, ~700 y no. 820 px deja la columna de respuesta en ≥ 490 px |
| A3 | En estrecho, el clic abre la tarjeta en una **hoja inferior** fija (diálogo, foco en «cerrar», Escape, el foco vuelve al chip) | **Añadido:** apilado, el panel queda debajo de la respuesta y «visible al lado» es imposible sin mover la página |
| A4 | Tarjetas por `ref`: cabecera mono `[n] ECSS-… · cláusula`, insignia de autoridad **normativa (azul), informativa (gris) o mixta (violeta)**, `requirement_uid`, ➕ `by cross-reference` / `N added`, y cada átomo con su verbatim formateado (y su tipo y autoridad si la tarjeta tiene más de uno). Debajo, plegado, «In context, not cited (N)» | La autoridad «mixta» es nueva: una cláusula con requisito y NOTE es las dos cosas |
| A5 | `format_cite_text`: párrafo por línea; **lista** desde dos líneas seguidas con marcador (`a.`, `iv)`, `1.`, `5.2.1.`, `(a)`, guion), con el marcador visible; **tabla** de cada tramo de líneas con ` \| ` si tiene ≥ 2 filas y todas el mismo nº de celdas, con la primera como cabecera; si no, **mono tal cual** | Muestra del corpus: de 150 átomos con `\|`, 37 son tabla entera, 71 tabla más texto y **42 tienen filas desiguales** (formatos de paquete de E-ST-70-41C), que van en mono. Las filas linealizadas («Clave: valor.») quedan como párrafos |
| A6 | «≈» con tooltip «Not verbatim» junto al chip de la cita no literal, colocado en Python (primer `[n]` de la cita tras su texto); si el texto no aparece, nota aparte «≈ Not verbatim: “…” [n]». Huecos en su bloque con icono y borde por tipo, **solo si `gaps` trae ese tipo** | El bloque de hueco se reconoce por el icono que compone el servidor y se confirma con el campo tipado |
| A7 | «Copy with references»: la respuesta en Markdown + `References` con `[n] estándar, clause …` por `ref`, construida en `copy_text`. `navigator.clipboard` con `execCommand` de respaldo; el botón dice «Copied ✓» 2 s | |
| A8 | Rechazo: solo el mensaje, sin panel | `show_evidence`, la regla de antes |
| A9 | Chips `button` con `aria-label` («Source 7: ECSS-… · A.3.3.38 · Informative») y `aria-pressed`; Tab / Enter nativos; foco visible con el acento; «≈» enfocable con su tooltip | |
| A10 | `distance` / `oversized` solo en el view-model de dev (`diag` por átomo) | Test |

En la carcasa (brief 1) se quedan las insignias de estado, el aviso de revisión, el de truncado y
«Technical limits». Se retiran `_render_evidence`, `_render_atoms` y `_expansion_note` de
`streamlit_app.py`, que este brief deja sin uso, y el caption «≈ Not verbatim» de `_render_checks`.

## 3. Lo que no se hizo

- **Partir un `cite_text` que llega en una sola línea** con `a.` / `b.` dentro: sería inferir
  estructura que el texto no marca. Se queda como párrafo; el arreglo está en el parser.
- **Tests del JS:** no hay infraestructura JS en el repo y no se añade para ~250 líneas que solo
  pintan. La lógica está en `presentation.py` (con tests); el comportamiento del JS lo cubre la UAT
  con Playwright, que mide cada criterio de la puerta.

## 4. Coste y hallazgo

Render iterado contra los fixtures del brief 1, sin coste. Pasada real final a través del
contenedor: **0,017 USD** (6 llamadas, con un reintento porque falló el arnés; `UX-uat-2.md`).

**El primer bloque tras arrancar el proceso tarda ~4 s** en aparecer (una vez por despliegue;
después es inmediato). Reproducido en una app mínima. Causa sin aislar; no es el escaneo de
manifiestos. Reportado, sin arreglo: no toca la puerta.
