# UX — Brief 7: título de cláusula y pulido final

> Rama `ux-frontend`, tras el brief 6. Backend (ingesta y contrato) y frontend. **Sin coste de LLM**
> salvo una pasada final en vivo ≤ 0,05 USD. **La re-ingesta es upsert** (no borra nada) y está
> autorizada por Salva; `corpus/` no se toca.

## 0. Cierre del brief 6 (decisiones del chat)

- **Filas de la UAT en `feedback`:** no se borran. Se marcan `review_status = 'rejected'` con
  `comment` intacto y una nota en el log de la operación (son 15, todas del 2026-11-06). No es
  irreversible y no contamina la revisión, que exporta solo `new`.
- **«Perfect» sobre una respuesta de catálogo:** fuera de `export` (ya está aprobada en el golden
  set); `list` la sigue contando como confirmación.
- **Importador de veredictos:** no se hace hasta el primer lote real.
- **Comentarios sin moderar:** se acepta; solo los leen el chat y Salva. Revisar si el producto se
  expone (M6).
- Transcribir los veredictos de `UX-3`…`UX-6` a `records.jsonl`. Todo esto en el commit del brief.

## 1. Título de la cláusula (R5 del brief 3)

| # | Decisión |
|---|---|
| T1 | En la ingesta, el título de `sections[].title` del JSON parseado se guarda por `(documento, cláusula)` en `chunks.metadata` (`section_title`). Re-ingesta por upsert; el `input_fingerprint` no cambia (lo embebido no cambia) |
| T2 | `section_title` en el átomo de `retrieved_context`. **No entra en el bloque de fuentes del prompt**: el prompt no cambia, así que la clave del catálogo tampoco debería cambiar. Si cambia, se reporta y para (invalidaría las 9 entradas) |
| T3 | Cabecera de tarjeta: `[n] ECSS-Q-ST-80C Rev.2 · 6.2.2.4 — <título>`; título truncado a una línea con el completo al pasar el ratón; sin título, como hoy. El «: » del verbatim es del parser: no se toca |
| T4 | Comprobar cobertura: % de cláusulas citadas en los fixtures y el catálogo con título; reportar los que no tengan |

## 2. Pulido

| # | Decisión |
|---|---|
| P1 | **Ejemplos como botones** (opción (a) de `UX-decisions-5.md` §4) en el estado vacío y en «Examples»: `st.button` por pregunta, texto completo partido en líneas, sin «…». Quitar el TODO |
| P2 | **A 390 px la navegación no se sale de la pantalla**: con iconos solos o en dos filas, lo que sea nativo y sin CSS interno |
| P3 | **Sombreado de citas más suave** (menos intensidad, sobre todo en oscuro); el contraste AA se mantiene |

## 3. UAT y cierre

Capturas claro/oscuro 1440/390: tarjeta con título (y una sin), estado vacío y «Examples» con
botones, navegación a 390, una respuesta con muchas citas. axe-core. Por API: la clave del catálogo
sigue igual tras la re-ingesta. `UX-decisions-7.md`, `UX-uat-7.md`, docs, CHANGELOG, **un commit**.
