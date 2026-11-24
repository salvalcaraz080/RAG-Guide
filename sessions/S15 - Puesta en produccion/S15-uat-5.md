# S15 — UAT del brief 5: cómo leer una respuesta

## Cómo se ejecutó

- **Sin coste:**
  - el front en modo producción (`FRONTEND_ENV=production`, Streamlit en el puerto 8502), contra el
    backend falso de UX (`scripts/ux_fixture_backend.py`, puerto 8600);
  - los fixtures de UI más la respuesta aprobada **q12** del catálogo, en una copia en el
    scratchpad;
  - `/docs` del stack de desarrollo de Salva, que monta el código y recarga.
- **Al terminar:** los dos procesos de la UAT, parados. El stack de Salva no se tocó.
- **Capturas:** `data/groundtruth/uat/screens/s15/brief-5/` (no commiteadas), con
  `uv run --with playwright python -m scripts.s15_uat_5 about|answers|docs`.
- **Evidencia:** `data/groundtruth/generation/runs/uat_s15_5_20261124.json`.
- **Registros:** `S15-5-*`, `pending`.

## 1. About, con la sección nueva y «Check» corregido

**Capturas:** `about_light_1440.png`, `about_dark_1440.png` y `about_light_390.png`.

- Las tres se leen enteras.
- A 390 px no hay scroll horizontal.
- Los iconos ⚠️ ❗ ↪️ y el ≈ se ven en los dos temas.

**Texto completo**, desde el paso «Check» hasta antes de «What it is not», tal como está en
`ABOUT_PAGE`:

```markdown
3. **Check.** Before the answer is shown, every quotation is compared word for word with the
   clause it cites. A quote that is not verbatim is marked ≈; an answer whose quote changed a
   verbal form such as *shall* into *should*, or makes a claim without a source, is flagged
   **Needs review**. This checks the quotes, not the reasoning: a verified quote does not prove
   that its clause supports the sentence (see below). What the search did not bring back is
   listed apart, never filled in.

#### How to read an answer

**The status badge** above each answer:

- **Complete answer**: every part of the question is answered, each claim with its source.
- **Partial answer**: part of the question is answered; the parts the search did not bring back
  are listed under the answer.
- **Not found**: nothing relevant in the passages retrieved for this question. It does not mean
  the standards are silent on it.
- **Out of scope**: the question is not about the ECSS standards, so it is not answered.
- **Needs review**, next to the status: a quote changed a verbal form such as *shall* into
  *should*, or a claim has no valid source (marked **[no source]**). Read the cited clauses before
  using the answer.

**`[n]` and the sources panel.** Each `[n]` opens its clause next to the answer: the standard, the
clause number and its title, and the text of the standard word for word. **Normative** text is
binding, such as requirements; **informative** text (notes, informative annexes, handbooks)
explains and is not binding. *shall*, *should*, *may* and *can* are in bold: hover to see what
each one makes of the sentence.

**≈ Not verbatim.** The quote was not found word for word in its clause. Treat it as a paraphrase,
not as the text of the standard.

**What a verified quote proves, and what it does not.** A quote without ≈ is word-for-word text
of the clause it cites. It does not prove that the clause supports the sentence it is attached
to: read the quoted text before relying on the statement.

**Your project's tailoring.** The assistant does not know your project's tailoring. Whether a
requirement applies to your project depends on the applicable requirements and the tailoring
agreed in your contract.

**What it could not answer**, listed under the answer:

- ⚠️ **What I could not find in the passages retrieved for this question**: the search did not
  bring it back. It does not mean the standards do not say it; it may be elsewhere, or worded
  differently. Try asking about it on its own.
- ❗ **The indexed ECSS standards contradict what the question assumes**: the premise of the
  question is wrong, and the clause that says so is cited.
- ↪️ **The standard delegates this to another indexed ECSS document**, or **The indexed ECSS
  standards leave this to another document**: the standard does not settle it and points
  elsewhere, with the clause that says so. If that document is indexed, ask about it directly.

**Notices** that can appear under an answer:

- *Nothing was found in the standards your question names*: those standards gave no passage;
  they may not be indexed (see **Indexed standards**).
- *This answer may have been cut off by the token limit*: normative content may be missing. Do
  not treat it as reliable.
- *This answer does not cite any source*: do not treat it as a normative reference.

**Rating an answer** (**Poor**, **Could be better**, **Perfect**) tells the maintainers which
answers to fix and which are good enough to keep as reference answers. A comment says what was
wrong. The answer is stored exactly as it was shown, and nothing about you.
```

## 2. Coherencia con el render

Producción, tema claro, 1440 px, con una captura recortada por respuesta (`concept_*.png`).

| Concepto de la guía | Respuesta | Qué se ve | ¿Coincide? |
|---|---|---|---|
| **Complete answer**, `[n]`, panel, Normative/Informative, verbos en negrita | `answered_multi` | Insignia verde «Complete answer», chips `[n]` y tarjetas con «Normative» / «Normative + informative» y *shall* en negrita | Sí |
| **Partial answer** y ⚠️ | catálogo **q12** | Insignia azul «Partial answer», «1 aspect not covered» y el bloque ⚠️ «What I could not find in the passages retrieved for this question:» | Sí |
| ↪️ **The indexed ECSS standards leave this to another document** | `partial_gaps` | El bloque ↪️ con ese encabezado y su cita `[n]` | Sí |
| ↪️ **The standard delegates this to another indexed ECSS document** | catálogo **q12** | **No se ve.** La remisión a M-ST-80 ya es una afirmación servida (§5.3.1, «Risk management for software shall be performed by cross-reference…»), así que el render la oculta (`gap.repeated`) | Sin ejemplo visible |
| **Needs review** y **≈ Not verbatim** | `synthetic_needs_review` | Insignia naranja «Needs review», ≈ junto a `[16]` y el aviso amarillo «Needs review: part of this answer…» | Sí |
| **Not found** | `synthetic_out_of_material` | Insignia gris «Not found» | Sí |
| **Out of scope** | `out_of_domain` | Insignia gris «Out of scope» | Sí |

**Sin ejemplo en los fixtures ni en el catálogo:**
- ❗ `premise_contradicted`;
- ↪️ dentro del corpus **servido** (el de q12 está oculto por repetido);
- `routing_filter_empty`;
- el aviso de respuesta cortada por el tope;
- el aviso de respuesta sin citas;
- `[no source]`.

Su texto lo comprueba D5 contra el código que los pinta, no contra una captura.

**Hallazgo:** el fixture `partial_gaps` guarda un `answer` compuesto antes de pre-M6b, y su bloque ⚠️
dice «I could not find in the indexed ECSS standards:». Es el encabezado viejo; el render real usa
el nuevo, como se ve en q12. Lo anoto en `S15-decisions-5.md` §6.

## 3. D5 discrimina

Añadí `"out_of_date"` a `GapKind` en local:

```
FAILED tests/frontend/test_reading_guide.py::test_every_gap_kind_is_explained_with_its_icon_and_heading[out_of_date]
1 failed, 14 passed
```

Revertido: `git diff app/schemas/query.py` sale vacío. Con la guía tal cual, los 15 tests pasan.

## 4. `/docs`

**Captura:** `docs_query_response.png`. Muestra el esquema `QueryResponse` con `status`, `gaps`,
`needs_review`, `degradations` y `served_from` desplegados.

- Cada uno con su `description`.
- `status` y `served_from` listan sus valores con su significado.
- El texto renderizado está en la evidencia (`docs.rendered_text`).

## 5. D7

| | Valor |
|---|---|
| `input_guards.GUARDRAILS_BOUND_SECONDS` | 3 × 10 + 0,5 + 1,0 = **31,5 s** |
| `frontend.config.GUARDRAILS_BOUND_SECONDS` | 31,5 s, igual (comprobado por el test) |
| Peor caso del servidor | 31,5 + 120 = 151,5 s |
| `query_timeout_seconds` por defecto | **166,5 s** (antes, 135) |

Tests: `test_the_mirrored_guardrails_bound_matches_the_backend`,
`test_the_query_timeout_covers_the_guardrails_the_deadline_and_a_margin` y
`test_with_the_defaults_the_client_waits_out_the_servers_worst_case`, todos en verde.

## 6. Suite

- `uv run pytest`: 2.004 pasados.
- `ruff check .`: limpio.
- `compose config -q`: válido.
- Clave del catálogo: `cc22cc5ed0afcc6c`, sin cambio.

## Veredicto

Juicio del chat, 2026-11-24. **Brief 5 aceptado: 5/5 ok, con dos remates de una cadena cada uno.**

| Comprobación | Veredicto | Razón |
|---|---|---|
| 1. About y su texto | ok | Render revisado en oscuro a 1440 px: jerarquía clara, los iconos se ven y no hay desbordes. El contenido cumple D2–D4. Las dos frases obligatorias están, y «Not found» y ⚠️ dicen explícitamente lo que **no** significan. **Remate de texto:** «**Normative** text is binding» es demasiado absoluto, porque lo normativo obliga solo donde el contrato hace aplicable el estándar. Pasa a «**Normative** text states what is required, such as requirements; whether it binds your project depends on your contract (see below)» |
| 2. Coherencia con el render | ok | Coinciden las 6 entradas que tienen ejemplo. Lo que no tiene ejemplo queda cubierto por D5 contra el código que lo pinta, que es suficiente: generar ejemplos costaría llamadas sin aportar al juicio |
| 3. D5 discrimina | ok | Un valor nuevo de `GapKind` pone el test en rojo. La exclusión de `misattributed` está bien razonada |
| 4. `/docs` | ok | Descripciones presentes y la forma del contrato intacta (mismo hash sin descripciones) |
| 5. D7 | ok | 166,5 s frente a un peor caso de 151,5 s, con la cota calculada a partir de las constantes y un test que ata la copia del front a la del backend |

**Remates para CC, sin brief y en un commit corto (`S15-closing`):**
1. El tooltip de «Partial answer»: «The parts the search did not bring back are listed under the
   answer.» Contradecía la guía; es una cadena, y la prohibición de tocar el render era para el
   render de las respuestas, no para un texto que miente.
2. La frase de «Normative» de arriba.
3. Pasar a `ok` los registros `pending` de los briefs 3, 4 y 5, según sus veredictos.

**Se queda como deuda** (`ARCHITECTURE.md` §7, UX): los fixtures de UI anteriores a pre-M6b guardan
el encabezado de hueco viejo. No afectan al producto; recomponerlos cuando se vuelva a tocar la UI.
