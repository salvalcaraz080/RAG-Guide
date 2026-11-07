# UX — Brief 2: bloque de respuesta con citas interactivas (Custom Components v2)

> Rama `ux-frontend`, tras el brief 1. Solo `frontend/`. **El backend no se toca.** El render se
> itera contra los fixtures del brief 1; **una pasada real autorizada ≤ 0,30 USD** solo para la UAT
> final. Cierra con la **puerta de salida** de `UX-resumen.md` §2.

---

## 0. Arquitectura

- **Un componente CCv2** (`st.components.v2.component`, sin iframe), en `frontend/components/answer/`,
  con su HTML/CSS/JS propio, **sin framework ni build** si es viable (JS plano); si hace falta build,
  justificarlo en decisions.
- Entrada: un **view-model** que construye `presentation.answer_view(message) -> dict`, **puro y
  testeado**. El componente no decide nada: no filtra, no cuenta, no infiere; solo pinta lo que le
  llega.
- Los clics en citas se resuelven **dentro del componente** (estado en el navegador): **sin rerun**.
  El componente solo devuelve a Python lo que necesite Python (p. ej. nada, o «copiado»).
- Tema: solo variables CSS de Streamlit (`--st-*`). Claro/oscuro sin duplicar CSS.
- Una instancia por turno del asistente, con `key` estable: los turnos anteriores siguen siendo
  interactivos.

## 1. Decisiones

| # | Decisión | Porqué |
|---|---|---|
| A1 | **Texto de la respuesta** con los `[n]` del `answer` servido convertidos en **chips** (mono, pequeños). Los marcadores `[n]` son el enlace del contrato con `citations[].ref`: el front los tokeniza para pintarlos, **no recompone** la respuesta desde `statements` (eso duplicaría el compositor del backend) | La cita es un control |
| A2 | **Hover** en un chip → tooltip con `estándar · cláusula · autoridad`. **Clic** → la cláusula se selecciona en el panel de fuentes (scroll y resaltado), sin mover el scroll de la página | Verificar en un clic |
| A3 | **Disposición:** en ≥ 1100 px, respuesta (≈ 60 %) y **panel de fuentes** (≈ 40 %) lado a lado, el panel con altura máxima y scroll propio; en estrecho, apilados con el panel debajo | Respuesta y fuente juntas |
| A4 | **Panel de fuentes:** tarjetas **Cited** por `ref`, cada una con cabecera mono `[n] ECSS-… · 5.2.4.8`, insignia de autoridad (normativa / informativa con color distinto), `requirement_uid` si existe, marca ➕ (por referencia / completada) y el **verbatim formateado**. Debajo, plegado, «In context, not cited (N)» igual que hoy | Mismo contrato de dos ejes, mejor pintado |
| A5 | **Formateo del verbatim** (`presentation.format_cite_text`, pura y testeada): párrafos donde hay saltos lógicos, listas numeradas/con letra reconocibles, y **tablas aplanadas con `|` → tabla HTML**. Regla: **no se añade, quita ni reordena ninguna palabra**; test de invariante: el texto plano del render normalizado (espacios) == `cite_text` normalizado. Si una tabla no se puede reconstruir con seguridad, se pinta en mono tal cual | Feedback de UAT; el verbatim es identidad |
| A6 | **Marcas inline:** una cita no literal lleva «≈» junto a su chip con tooltip («Not verbatim»); los huecos tipados, en su bloque con icono como hoy pero con el estilo del componente; *needs review* y la insignia de estado siguen siendo de la carcasa (brief 1) | La señal donde está la cita |
| A7 | **Copiar con referencias:** botón que copia la respuesta en Markdown + una lista «References» con `[n] estándar, cláusula`. Sin llamar al backend | Uso real: pegar en un informe |
| A8 | Rechazos (`out_of_domain`, `out_of_material`): el componente pinta solo el mensaje, sin panel (la regla `show_evidence` de hoy) | Sin cambio de producto |
| A9 | Accesible: chips son `button` con `aria-label`, navegables por teclado (Tab/Enter), foco visible | Mínimo de calidad |
| A10 | `distance`/`oversized` siguen solo en dev (el view-model los lleva solo si `is_dev`) | Sin cambio |

## 2. Tests

- `answer_view` sobre los 8 fixtures: chips ↔ `citations` (todo `[n]` del texto tiene tarjeta y
  viceversa; un `[n]` sin cita se pinta como texto y se reporta), ejes cited/uncited, rechazo sin
  panel.
- `format_cite_text`: invariante de palabras sobre **todos** los átomos de los fixtures y sobre una
  muestra de ≥ 200 átomos del corpus con tablas; casos de lista y tabla.

## 3. UAT (render) y puerta de salida

Capturas Playwright claro/oscuro, 1440 y 390 px: respuesta con panel, chip en hover, chip clicado con
la tarjeta resaltada, un turno **anterior** clicado, tabla formateada, rechazo, copia (contenido del
portapapeles en el UAT). Medir el tiempo clic → tarjeta visible. Una pasada real final (2–3
consultas) para confirmar contra el backend vivo. Capturas en `captures/brief-2/`.

En `UX-uat-2.md`, **veredicto explícito de cada criterio de la puerta** (`UX-resumen.md` §2) con su
evidencia. Si alguno falla, no se itera: se reporta el porqué y se para; el chat decide la migración.

## 4. Cierre

`UX-decisions-2.md`, `UX-uat-2.md`, `ARCHITECTURE.md` §4, `CLAUDE.md`, CHANGELOG, **un commit**.
