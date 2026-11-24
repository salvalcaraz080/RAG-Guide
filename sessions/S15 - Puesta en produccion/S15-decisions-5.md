# S15 — Decisiones del brief 5: cómo leer una respuesta

> **Hecho:** D1–D7. Commit en local sobre `s15-llmops`, **sin push** hasta diciembre. **Coste real:
> 0.** Cierra S15.
>
> La clave del catálogo no cambia (`cc22cc5ed0afcc6c`), y la forma del contrato tampoco: el hash del
> esquema sin descripciones es el mismo de antes.
>
> **Dos cosas para el chat:**
> - El tooltip de la insignia «Partial answer» repite la frase que D4 corrige en About (§6).
> - Un fixture de UI guarda un encabezado de hueco antiguo (UAT §2).

Etiquetas: **[agnóstico]** vale para cualquier RAG con citas; **[dominio]** es propio de RAG-ECSS.

---

## 1. D1–D3 — «How to read an answer» en About — [agnóstico]

- **Dónde:** una sección de `ABOUT_PAGE`, entre «How an answer is made» y «What it is not». Sin
  página ni entrada de navegación nuevas.
- **Vocabulario:** sacado del código, no inventado.
  - Las etiquetas de las insignias (`_STATUS_BADGES`, `NEEDS_REVIEW_BADGE`).
  - Los iconos y encabezados de hueco (`composition.NOT_FOUND_HEADER`, `TYPED_GAP_BLOCKS`).
  - `[no source]` (`UNSOURCED_MARK`).
  - «≈ Not verbatim», el tooltip del componente.
  - Los avisos de `streamlit_app.py` y las valoraciones (`RATINGS`).
- **Entradas:**
  - insignias de estado, más «Needs review»;
  - `[n]` y el panel de fuentes, con normativo e informativo y los verbos modales;
  - ≈;
  - **qué prueba y qué no prueba una cita verificada** (D3, primera frase);
  - ***tailoring* del proyecto** (D3, segunda frase);
  - los tres huecos;
  - los tres avisos que ve un lector en producción;
  - las valoraciones.
- **Avisos en producción:**
  - de las degradaciones, solo `routing_filter_empty` («Nothing was found in the standards your
    question names»); las demás solo aparecen en el diagnóstico de dev;
  - fuera de `degradations`, la UI pinta en producción el aviso de respuesta cortada por el tope y
    el de respuesta sin citas. Los incluí porque el usuario los ve.
- **Valoraciones:** el texto dice para qué sirven (qué corregir, qué guardar como referencia) y qué
  se guarda (la respuesta tal como se sirvió y nada del lector), como hace `feedback.py`.
- **Dos detalles de redacción:**
  - La entrada de ↪️ cita los **dos** encabezados del render: «The standard delegates this to
    another indexed ECSS document» y «The indexed ECSS standards leave this to another document».
  - ⚠️ dice qué significa y qué **no** significa: «does not mean the standards do not say it», con
    una acción («Try asking about it on its own»).

## 2. D4 — Paso «Check» corregido — [agnóstico]

| Antes | Ahora |
|---|---|
| «every quotation is compared word for word with its clause» | «… with the clause it cites» |
| — | «This checks the quotes, not the reasoning: a verified quote does not prove that its clause supports the sentence (see below).» |
| «What the indexed standards do not cover is listed apart, never filled in.» | «What the search did not bring back is listed apart, never filled in.» |

## 3. D5 — La guía no se pudre — [agnóstico]

`tests/frontend/test_reading_guide.py`, sobre el tramo de la guía en `ABOUT_PAGE`, con los espacios
colapsados.

| Literal | Cómo se comprueba | Excluidos, con motivo |
|---|---|---|
| `Status` | `**<etiqueta de la insignia>**` en la guía, para cada valor, leído de `_STATUS_BADGES` (un valor sin insignia falla con `KeyError`) | — |
| `GapKind` | El icono de `_GAP_ICONS` y **cada** encabezado de `composition` para ese tipo | — |
| `QuoteVerdict` | Mapa explícito: `verified`, `not_found` y `modal_edit` → su texto en la guía; el mapa más las exclusiones tiene que ser igual al Literal | `misattributed`: se sirve bajo su cláusula como verificada, y el lector no lo ve |
| `DegradationKind` | Mapa: `routing_filter_empty` → el texto del aviso, que debe estar **también** en `streamlit_app.py`; el mapa más las exclusiones tiene que ser igual al Literal | Las otras siete: diagnóstico de dev |

**Además se comprueba:**
- la insignia «Needs review» y `[no source]`;
- los otros dos avisos, en la guía y en `streamlit_app.py`;
- las tres valoraciones;
- las dos frases de D3.

**Discrimina:** con `"out_of_date"` añadido a `GapKind` en local, falla
`test_every_gap_kind_is_explained_with_its_icon_and_heading[out_of_date]`. Revertido sin diff.

**Lo que no cubre:** que la explicación sea **correcta**. Comprueba que existe y que usa las
palabras del render; el juicio es del chat (UAT §1).

## 4. D6 — `description` en el contrato — [agnóstico]

- **Las cuatro listas de valores** (`Status`, `QuoteVerdict`, `GapKind` y `DegradationKind`) son
  constantes de módulo, cada una con todos sus valores y su significado. Las usan los campos que
  llevan ese Literal: `QueryResponse.status`, `VerifiedQuote.verdict`, `ServedGap.kind` y
  `Degradation.kind`.
- **Todos los campos de `QueryResponse`** llevan una frase; también `Citation`, `aspect`, `literal`,
  `stage` y `detail`.
- **Los límites, también aquí:** «Verified means verbatim, not that the clause supports the
  statement.» `not_in_material` y `out_of_material` dicen «not: the corpus does not».
- **El test que fijaba el esquema** (`test_the_public_response_schema_is_unchanged`) hasheaba el
  esquema entero, y documentar lo rompía.
  - Ahora hashea la **forma**, sin las `description`.
  - Comprobado antes de cambiarlo: el esquema viejo sin descripciones y el nuevo sin descripciones
    dan el mismo hash (`05616de8…`). La forma no cambió.
  - Un campo nuevo sigue poniéndolo en rojo.
- **Sin efecto en el modelo:** el esquema de generación está en `generation.py` y no lo toqué. La
  huella del prompt y la clave del catálogo son las mismas.

## 5. D7 — Timeout del cliente con la cota de los guardrails — [agnóstico]

- **Backend:** `input_guards.GUARDRAILS_BOUND_SECONDS = (OPENAI_MAX_RETRIES + 1) ×
  OPENAI_REQUEST_TIMEOUT_SECONDS + Σ min(INITIAL_RETRY_DELAY · 2ⁿ, MAX_RETRY_DELAY)`, con las
  constantes del SDK (`openai._constants`): **3 × 10 + 0,5 + 1,0 = 31,5 s**.
  - `OPENAI_MAX_RETRIES = 2` pasa a ser constante en `app/config.py`, y el cliente de moderación la
    usa.
- **Front:** la imagen no lleva el backend, así que `frontend/config.py` replica los cuatro números
  y calcula la cota con la misma fórmula.
  - `test_the_mirrored_guardrails_bound_matches_the_backend` compara las dos cotas y sus entradas.
  - `query_timeout_seconds` = cota + deadline + 15.
- **Resultado:** 31,5 + 120 + 15 = **166,5 s**. Antes eran 135, por debajo de los 151,5 s del peor
  caso del servidor.
- **Lo que la cota no cubre:** un `Retry-After` de OpenAI, que el SDK respeta hasta 60 s por espera.
  Anotado en `ARCHITECTURE.md` §3; no se acota aparte.

## 6. Para el chat

- **El tooltip de «Partial answer»** (`_STATUS_BADGES["partial"].help`) dice «What the indexed
  standards do not cover is listed under the answer». Es la misma frase que D4 corrige en About, y
  ahora la guía y el tooltip se contradicen. El brief prohíbe tocar el render, así que no lo cambié.
  Arreglarlo es cambiar una cadena: «The parts the search did not bring back are listed under the
  answer».
- **Fixtures con texto antiguo:** `partial_gaps` (y probablemente los demás capturados antes de
  pre-M6b) guardan `answer` con el encabezado viejo, «I could not find in the indexed ECSS
  standards». El render real compone con el nuevo; se ve en la q12 del catálogo. Recomponer los
  fixtures sería trabajo de UX, sin coste.

## 7. Documentación

- **`ARCHITECTURE.md`:**
  - §3: la cota de los guardrails y el peor caso, 151,5 s frente a 166,5 s;
  - §4: About con la guía, sus dos límites, el test de D5 y las `description`;
  - §4: timeout del front;
  - §6: variables;
  - §7, «Soporte de una afirmación»: el límite se le dice al usuario, pero no se resuelve, así que
    el punto se queda.
- **`CLAUDE.md`:** About con la guía, timeout del front, brief 5 y cierre de S15.
- **`RUNBOOK.md` §14:** el timeout del front.

## 8. Lo que queda, con su motivo

| Pendiente | Motivo |
|---|---|
| Push de los briefs 2b–5 | Sin minutos de Actions hasta diciembre |
| Tooltip de «Partial answer» | Es render; decisión del chat (§6) |
| Ejemplos sin fixture: ❗, ↪️ dentro del corpus servido, avisos de corte y sin citas, `[no source]`, `routing_filter_empty` | No hay ninguna respuesta guardada que los muestre (UAT §2). Generarlos costaría llamadas |
| Juez de soporte por cita | Fuera de alcance; la guía declara el límite |
