# S19 · Brief 2 — Promoción de los 202: puerta de cobertura, embebido y base nueva

**Rama:** `s19-corpus-servido`, sobre `60ca68a`. Un commit, con push. **Issues:** `closes #14`.
**Coste:** una pasada real de embeddings, ~0,21 USD (10,5 M tokens), más los embeddings de las
consultas del arnés (< 0,001 USD). **Sin generación.**

**Precondición, cumplida:** Salva aprobó en el chat, el 2026-12-09, pasar `corpus/manifest.yaml` de 26 a 202 (descongelar `corpus/`).

## Veredicto del brief 1 (lo transcribe este commit)

- Brief 1: **ok**.
- **G5 se acepta medida por cláusula.** Ninguna cláusula de los 202 pierde su título, y Q-ST-80C pasa a
  1,00. Las tres bajadas por proporción de chunks vienen de cláusulas que ya no tenían título y ahora
  tienen más trozos. **#14 se cierra con este commit.**
- La excepción de Q-ST-70-40C en la puerta de cobertura queda aceptada (ver abajo).

## Objetivo

Que los 202 documentos estén embebidos y cargados en una base nueva, con la cobertura comprobada en el
pipeline, y medir antes de pagar generación si el retrieval del CORE empeora con cinco veces más chunks.

## Decisiones cerradas

**1 · Pies de tabla o figura retirados.** Un texto cuyas líneas no vacías son todas un pie de
tabla o figura con una marca de retirada («Table 53: <<deleted…>>», «Table 41 <<deleted>>»,
«Figure 114: << deleted and moved… >>») es un marcador `withdrawn`. Se aplica en `corpus/markers.py`,
el mismo predicado. Una línea con texto propio («Table 102: Classes of…») hace citable el chunk
entero, como hoy. Los 21 de `s19a` son la declaración previa.

**2 · Puerta de cobertura en el pipeline.** Paso nuevo entre `chunk_all` y `embed_all`, que sale con
código ≠ 0 si un documento queda bajo su suelo:
- Word: `pdf_in_chunks` ≥ 0,80. PDF: ≥ 0,95.
- Excepciones en un fichero versionado, en `corpus/`, cada una con su causa en una línea. Hoy solo hay
  una: **ECSS-Q-ST-70-40C**, «Tabla 10-1 como cuatro EMF y Figura 4-1 en Visio: el texto está en
  imágenes».
- Es un suelo absoluto. No compara con una pasada anterior.

**3 · Promoción.**
- Antes de escribir, **copia** `data/processed/` a `data/processed.s18-26/`.
- `corpus/manifest.yaml` pasa a los 202 (el de `s19a`).
- Pipeline completo hasta `embed_all`, con los RUNBOOK. Una sola pasada de embeddings.
- `chunk_all --check` y `embed_all --check` dan 0 al terminar.

**4 · Base nueva, al lado de la vieja.** Una segunda base de datos, `rag_ecss_202`, en el mismo
Postgres. Migraciones, rol de la API, permisos e ingesta con `init` o a mano.
- La ingesta debe descartar **0** marcadores: `chunk_all` ya los saca.
- La base `rag_ecss` (26) no se toca.
- El stack servido sigue apuntando a `rag_ecss` hasta la aceptación del brief 4. El cambio de base es
  una variable, y queda documentado en el RUNBOOK.

**5 · Sin índice vectorial.** Búsqueda exacta, como hoy.

## Medición (sin generar)

**M1 · Retrieval del CORE contra las dos bases.** Con el arnés de retrieval y `defaults`, las 29
consultas de v3 contra `rag_ecss` y contra `rag_ecss_202`, el mismo día:
- **R@k sobre los relevantes ya juzgados**, por consulta y total.
- **Dilución:** de las cláusulas entregadas, cuántas vienen de documentos nuevos y cuántas están sin
  juzgar.
- Las parejas sin juicio se exportan para el brief 3, sin juzgarlas. La medición saldrá `INVALID` por
  diseño, porque el golden set no cubre los nuevos. Se reporta como recall de referencia, no como
  medición aceptada.

**M2 · Latencia de la búsqueda exacta** sobre `rag_ecss_202`: mediana y p95 de la etapa `db` en las 29
consultas, y un `EXPLAIN ANALYZE` de una consulta. Compárala con `rag_ecss`.

**M3 · Humo de dominio nuevo** (`/search`, sin generación), tres preguntas que fija el chat:
1. «What thermal control coatings are used for spacecraft radiators and what are their absorptance
   and emittance?»
2. «How is the margin of safety of a bolted joint calculated?»
3. «What are the derating rules for ceramic capacitors?»

Lista los 10 primeros resultados (documento, cláusula y primeras palabras) en `S19-uat-2.md`, con
`verdict = pending` en `records.jsonl`. El juicio lo pone el chat.

## Guardas preregistradas

- **G0 · Lo servido intacto:** la base `rag_ecss` y su recuento (13.695 chunks), y `accepted.json`.
- **G1 · Marcadores:** los 21 de `s19a` salen; ningún otro chunk cambia de texto. Chunks esperados:
  69.157 − 21 = 69.136.
- **G2 · Puerta:** pasa con la única excepción declarada. Si otro documento queda bajo su suelo, para y
  di por qué.
- **G3 · Carga:** `rag_ecss_202` tiene 202 documentos y tantos chunks como `chunks.json`. 0 descartes y 0
  supervivientes del oráculo.
- **G4 · Retrieval del CORE:** R@k total sobre los juzgados en `rag_ecss_202` ≥ el de `rag_ecss` − 0,05,
  y ninguna consulta de los estratos `names_standard`, `generic`, `paraphrase` ni `multi_turn` pierde más
  de 0,20. **Si falla, no ajustes nada** (top_k, routing, filtros): para y reporta por consulta qué
  cláusulas del CORE desplazó qué documento nuevo.
- **G5 · Latencia:** p95 de la etapa `db` ≤ 1 s. Si no, para: es el gatillo de HNSW.

## Entregables

- `S19-decisions-2.md`: las guardas con su resultado, la tabla de M1 por consulta (las dos bases), M2,
  la ruta del export de parejas sin juicio y su recuento, y el coste real.
- `S19-uat-2.md` con los registros `pending`.
- Transcribir a `records.jsonl` el veredicto del brief 1 (no tenía UAT: solo si hay registros).
- `ARCHITECTURE.md` §0: los artefactos pasan a 202 (documentos, chunks, huella, versión, ventana); la
  base servida sigue siendo la de 26; puerta `CLOSED` hasta la aceptación. §5: la puerta de cobertura
  y la segunda base. RUNBOOK, CHANGELOG y CLAUDE.md al día.
- Un commit (`feat: …`, `closes #14`) y push.

## Qué NO hacer

- No generar respuestas ni lanzar el arnés de generación.
- No cambiar defaults de retrieval aunque M1 sugiera algo.
- No borrar `rag_ecss` ni `data/processed.s18-26/`.
- No escribir `accepted.json`.
