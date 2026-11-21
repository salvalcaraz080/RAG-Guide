# pre-M6b — Decisiones del brief 2: correcciones deterministas (P3, P5, P6) y redacción del hueco (P2)

> **No hizo falta regenerar:** validación y composición se reaplican a lo guardado, así que la
> pasada de 0,15 USD no se usó. La UAT costó **0,0096 USD** (tres preguntas en vivo). Prompt y
> retrieval, intactos. UAT en `pre-M6b-uat-2.md`. Artefactos (no commiteados):
> `data/catalog/recomposed/candidates_20261106T135312Z_recomposed_2026-11-14T171951Z.json` y
> `data/groundtruth/generation/quality/quality_20261106T135312Z_recomposed_…_20261114-182111.md`.

---

## 1. Hecho

### `app/services/refinement.py`

Va tras `verify`, es puro e idempotente y decide **qué se muestra**, nunca qué se afirma. Detalle en
`ARCHITECTURE.md` §5, «Contrato de citación», paso 7.

- **D1 y D2, remisión dentro del corpus.** Se resuelve un `delegated` cuya cita nombra solo
  estándares indexados distintos del suyo.
  - Usa `references.extract` y `normalize_standard` contra los `canonical_doc_id` de `documents`,
    los mismos que lista `GET /standards`.
  - Ese `delegated` lleva `ServedGap.destination` («ECSS-Q-ST-20C, clause 5.4.2») y se compone en
    su propio bloque, «↪️ The standard delegates this to another indexed ECSS standard:», con
    `→ destino` tras su cita y su `[n]`.
  - `Verification.delegated_to_indexed` lleva `aspect`, `destination` e `injected`.
  - El panel de dev lo muestra.
- **D3, cita colgante.** Afecta a una cita literal que acaba en *lead-in* y no lleva sus ítems: ni
  tras ella en su afirmación, ni en la siguiente si cita la misma cláusula.
  - Recibe `VerifiedStatement.continuation` (`ref`, `items`, `more`).
  - Los ítems son las líneas sangradas o con marcador justo debajo del *lead-in* en su chunk,
    verbatim, hasta 8. Si hay más, se añade «…and N more in [n]».
  - Se componen como viñetas anidadas. En un párrafo, lo cierran y forman lista propia.
  - El front los pinta como verbatim.
- **D4, cita repetida.** Una cita mostrada aparte con al menos la mitad de sus palabras de contenido
  ya en su afirmación lleva `VerifiedQuote.repeated`.
  - `shown_apart` pasa a ser falso: no se pinta y sus refs no se marcan si la afirmación no los
    lleva.
  - Sigue en `statements`.
  - La cuentan `quotes_repeated` y `quotes_shown_apart`, que ya no la incluye.
- **D5, el encabezado.** Ahora dice «What I could not find in the passages retrieved for this
  question:» (`composition.NOT_FOUND_HEADER`).
- **Releer lo guardado.** `stored_answer` y `recompose` leen un `QueryResponse` guardado y lo
  recomponen.
  - Comprobación: la composición vieja aplicada a lo guardado reproduce **byte a byte** el texto
    servido de las 26, salvo el encabezado.

### El catálogo

La **clave de validez no cambia**: cubre lo que da forma a la generación, no la composición. El
texto servido sí cambia, así que `scripts/catalog.py recompose`:

- recompone las 9 entradas aprobadas (6 cambian de texto) desde lo guardado, sin regenerar;
- escribe las 26 candidatas recompuestas aparte, sin tocar el original.

`check` sigue dando 9 válidas, con la clave `4abad3bb389984b9`. El diff de `catalog.json` es la
revisión.

### Tests, detectores y atribución

- **Tests:** `tests/app/test_refinement.py`, 19 casos (uno de extremo a extremo por
  `answer_query`). Hay casos nuevos en el front (sublista y verbatim de los ítems) y en
  `quality.py`. Se reescribieron:
  - el hash del esquema de `QueryResponse`, que cambia por contrato;
  - el texto esperado del bloque de huecos.
- **Detectores**, ajustados a los campos nuevos: P3 ignora lo servido con `destination`, P5 ignora
  lo que lleva `continuation` y P6 ignora lo `repeated`. `quality.py` acepta un fichero recompuesto.
- **Atribución (§0 del brief):** q03 → P1, q06 → P4 y P7, q16 → P3 y P7.

### Lo que el brief no fijaba y decidí

- **Dónde se resuelven los documentos indexados.** `llm_service` no toca la base, así que el
  proveedor los pasa en `RetrievedContext.known`. Hay un invariante con test: «con routing apagado
  no se leen los documentos». Por eso solo los pasa si ya los leyó, y con los defaults (`filter` y
  `clause_standard`) siempre lo hace. **Si routing y referencias están apagados, ninguna remisión se
  resuelve dentro del corpus** y se sirve como antes.
- **Qué cuenta como «a otro estándar indexado».** Todas las referencias de la cita que nombran un
  estándar resuelven a un documento cargado **distinto del de la propia cita**.
  - Si una nombra un documento no indexado o ambiguo, va al bloque de siempre: «another document»
    no sería falso a medias.
  - Una referencia sin estándar («clause 7.1») no cuenta.
  - Si la cita nombra su propio estándar, tampoco cuenta: no es «otro».
- **`injected`.** La cláusula destino o una subcláusula suya estaba en el contexto. Para un
  documento entero, un anexo o una tabla, basta con cualquier cláusula de ese documento. Es la misma
  regla que `delegated.py`, salvo en anexo y tabla, donde no se conoce el export de cláusulas en
  tiempo de petición.
- **El destino como texto plano** (`→ ECSS-Q-ST-20C, clause 5.4.2`), sin cursiva. El tokenizador del
  front solo entiende `**negrita**`, y un `*` suelto se vería tal cual.
- **Ítems de D3.** Las líneas que siguen al *lead-in* en el mismo chunk mientras estén sangradas o
  empiecen por un marcador (`a.`, `1.`, `-`, `•`), sin el bloque «Expected output».
  - Si algún ítem ya tiene la mitad de sus palabras alrededor de la cita, no se añade nada: la
    respuesta ya los da.
  - Los ítems no entran en los recuentos por veredicto. Son literales por construcción, porque se
    toman del `cite_text`, y los cuenta `continuations`.
- **La medida de palabras de D4 usa el `content_words` de la verificación**, no el `words` del
  detector, con el mismo umbral de la mitad. Dan los mismos 4 casos.

---

## 2. Medida

Detectores del brief 1 sobre las 26 candidatas, antes y después de recomponer:

| Patrón | Antes (casos · detectados de lo atribuido) | Después |
|---|---|---|
| P1 | 25 · 5/5 | 25 · 5/5 (sin cambio, no es de este brief) |
| P1 (template) | 16 · 5/5 | igual |
| P2 | 12 · 3/3 | igual |
| P2 (`in_corpus_not_injected`) | 4 · 2/3 | igual |
| **P3** | **3 · 3/3** (q12, q16, q22) | **0** |
| **P5** | **2 · 1/2** (q09, dos citas) | **0** |
| **P6** | **4 · 4/4** (q02, q10, q12, q24) | **0** |

**Residuos:**

- **q25 (P5).** Nunca lo detectó el instrumento: la lista llega partida en la viñeta siguiente. D3
  tampoco lo toca, porque los ítems sí están.
- **q12.** La remisión se sirve dentro del corpus, pero con `injected: true`: la respuesta estaba
  en las fuentes. La composición no puede responder con ella sin inventar texto. Es para el brief 4.
- **El P6 «misma cita repetida» en afirmaciones seguidas** no tuvo casos en las 26.

**Métricas deterministas de cita** sobre las 26:

- `citations`, recuentos por veredicto (`verified`, `misattributed`, `modal_edit`, `not_found`,
  `invalid_ref`, `non_literal`, `unsourced`), `status` y `needs_review` salen **idénticos** en las
  26.
- Por tanto, recall condicionado, precisión y literalidad no se mueven.
- Los ítems de D3 no entran en esas cuentas. Tampoco se pierde ninguna cita por D4: en las 4
  ocultas, los refs de la cita ya estaban en la afirmación.

**Hallazgo:** las **4** citas mostradas aparte de las 26 eran repeticiones. Hoy, en este conjunto,
«mostrar la cita literal que el modelo parafraseó» no sirvió nada que no fuera ruido. El mecanismo
sigue para cuando la afirmación diga algo distinto de su cita.

---

## 3. UAT

`pre-M6b-uat-2.md`: diez casos con `verdict = pending`, más capturas.

En vivo, la varianza del modelo hizo que:

- q12 no declarara la remisión;
- q09 no dejara un *lead-in* colgante.

Las versiones recompuestas de las guardadas muestran las dos correcciones. Dos observaciones para
el chat:

- **q22: la remisión sale dos veces**, como afirmación del cuerpo y como hueco. Ahora las dos se leen
  dentro del corpus.
- **El encabezado dice «standard»** también ante un handbook (q09 en vivo, Q-HB-80-01A).

---

## 4. Parado y pendiente

- **Texto de rechazo `out_of_material`.** Sigue diciendo «I could not find this in the indexed ECSS
  standards.», con la misma afirmación sobre el corpus que D5 corrige en el encabezado. El brief
  nombra solo el encabezado, así que **no lo toqué**. Decisión del chat.
- **Duplicado afirmación + hueco `delegated`** (q22). Es una regla de composición nueva: ocultar el
  hueco cuya cita ya es una afirmación servida. No la cubre el brief. Decisión del chat.
- **Bloque de remisión para un handbook.** «The standard delegates this to another indexed ECSS
  standard» se lee mal cuando el destino es un HB. Con `document_type` de `/standards` se podría
  decir «document». Decisión del chat.
- **Para el brief 4:** `delegated_to_indexed.injected` ya está en el contrato para medir la regla de
  prompt. En las 26 hay una remisión con destino inyectado (q12) y dos sin él (q16, q22). En vivo,
  las dos remisiones tenían su destino inyectado.
- **Medida de la tasa de aprobación:** como dice el brief, una sola vez, tras el brief 4.
- **Merge a `main`:** lo hace Salva.
