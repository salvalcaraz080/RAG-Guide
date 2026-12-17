# S19 · Decisiones del brief 2 — Promoción de los 202: puerta de cobertura, embebido y base nueva

Rama `s19-corpus-servido`, un commit (`closes #14`). Veredicto del brief 1 transcrito: no hay
registros de UAT de S19 anteriores a este brief, así que no hay nada que transcribir en
`records.jsonl`.

## Resultado

Los 202 documentos están troceados (69.141 chunks), embebidos y cargados en `rag_ecss_202`; la base
servida (`rag_ecss`, 26) no se ha tocado. **Todas las guardas pasan** (G1 con una desviación de
cifra que hay que validar, y G4 con la salvedad de que la medida es inválida por diseño). La
parada obligatoria que hubo fue la segunda pasada de embeddings, aprobada por Salva.

## Guardas

| Guarda | Resultado |
|---|---|
| G0 | `rag_ecss`: 26 documentos y 13.695 chunks, igual que antes; `accepted.json` con el mismo sha256; `data/processed.s18-26/` intacta. |
| G1 | 16 chunks fuera, 0 nuevos, 0 cambiados frente a `data/diagnostics/s19a`: **69.141, no 69.136**. La decisión 1 pide dejar citable un chunk con una línea de texto propio, y 5 de los 21 de s19a son así (por ejemplo Q-ST-60-13C §4, §5 y §6, o E-ST-20-08C §10.1.1.3). Validado por el chat: 16, los 5 mixtos se quedan. |
| G2 | La puerta pasa: 202 documentos, 201 sobre su suelo, 1 excepción declarada (`ECSS-Q-ST-70-40C`, 0,7229), 0 bajo el suelo. Mínimos: PDF 0,9629 (`ECSS-E-HB-32-21A`), `.doc` 0,8278 (`ECSS-E-ST-70-32C`). |
| G3 | `rag_ecss_202`: 202 documentos, 69.141 chunks (los de `chunks.json`), 69.141 con vector, `non_citable` 0, 0 descartes, 0 supervivientes del oráculo. |
| G4 | R@k sobre lo juzgado, total: **0,351 (26) → 0,339 (202)**, baja 0,012 (límite 0,05). Ninguna consulta de `names_standard`, `generic`, `paraphrase`, `multi_turn` baja más de 0,20 (la peor, q13, −0,051). |
| G5 | p95 del `db`: 251,8 ms (202), 121,6 ms (26). Muy por debajo de 1 s: el HNSW no se dispara. |

## Hallazgo: NUL en el texto de un PDF (parada, aprobada)

La primera carga falló con `invalid byte sequence for encoding "UTF8": 0x00`: 9 chunks de
`ECSS-E-HB-32-24A` llevaban NUL, el glifo que la extracción del PDF no sabe leer en una ecuación.
Se arregló en el origen, con tres cambios que aprobó Salva:

- El adaptador PDF sustituye ese carácter por U+FFFD y lo cuenta: **52 sustituciones en 11
  documentos** (HB-31-01 P14A 1, P5A 2; HB-32-20 P1A 5, P2A 3, P3A 1, P4A 4, P5A 3, P6A 2, P7A 2;
  HB-32-21A 4; HB-32-22A 3; HB-32-24A 22). Solo los 9 chunks de HB-32-24A (23 apariciones, por el
  solape) llegaban a un chunk; los demás estaban en texto que no se trocea.
- Búsqueda de controles C0 (salvo tab, LF y CR) y DEL en los 69.141 chunks, en las dos rutas: solo
  NUL, solo en esos 9 chunks. No había más.
- `chunk_all` sale con código 1, sin escribir, si un `embed_text` o `cite_ref.text` lleva uno.

Esto obligó a re-trocear y re-embeber todo (el fingerprint del corpus cambia): la huella pasa de
`86b32c1e25294ef9` a `6ad0d64cd2977082`.

## M1 · Retrieval del CORE contra las dos bases

`defaults`, 29 consultas v3, mismo día. **Medida inválida por diseño**: los juicios son los de los
26 documentos, así que lo no juzgado cuenta como no relevante. Además, la base de 26 está troceada
con la ventana anterior (13.695 chunks) y la de 202 con la nueva: la diferencia mezcla el efecto de
los documentos nuevos y el del troceo (consultas sin ninguna cláusula nueva entregada, como q01 o
q24, cambian de entrega).

| consulta | estrato | R@k 26 | R@k 202 | Δ | entregadas 26 | entregadas 202 | de documentos nuevos | sin juzgar |
|---|---|---|---|---|---|---|---|---|
| q01 | names_standard | 0.104 | 0.104 | +0.000 | 17 | 14 | 0 | 3 |
| q02 | names_standard | 0.500 | 0.500 | +0.000 | 9 | 9 | 0 | 0 |
| q03 | generic | 0.500 | 0.450 | -0.050 | 17 | 19 | 2 | 2 |
| q04 | generic | 0.579 | 0.579 | +0.000 | 17 | 17 | 0 | 0 |
| q05 | paraphrase | 0.176 | 0.157 | -0.020 | 14 | 13 | 0 | 1 |
| q06 | comparative | 0.333 | 0.389 | +0.056 | 12 | 19 | 2 | 6 |
| q07 | comparative | 0.219 | 0.250 | +0.031 | 11 | 10 | 0 | 0 |
| q08 | cross_standard | 0.319 | 0.234 | -0.085 | 21 | 30 | 18 | 18 |
| q09 | cross_standard | 0.273 | 0.255 | -0.018 | 24 | 23 | 0 | 0 |
| q10 | multi_turn | 0.435 | 0.478 | +0.043 | 12 | 13 | 0 | 0 |
| q11 | names_standard_xref | 0.171 | 0.171 | +0.000 | 28 | 29 | 1 | 1 |
| q12 | names_standard_xref | 0.231 | 0.231 | +0.000 | 23 | 23 | 0 | 0 |
| q13 | paraphrase | 0.077 | 0.026 | -0.051 | 7 | 13 | 9 | 11 |
| q14 | multi_turn | 0.040 | 0.060 | +0.020 | 16 | 16 | 2 | 2 |
| q15 | graph_document_pointer | 0.407 | 0.407 | +0.000 | 17 | 17 | 0 | 0 |
| q16 | graph_document_pointer | 0.133 | 0.133 | +0.000 | 13 | 13 | 0 | 0 |
| q17 | graph_drd | 0.667 | 0.667 | +0.000 | 5 | 4 | 0 | 0 |
| q18 | graph_drd | 0.818 | 0.818 | +0.000 | 18 | 18 | 0 | 0 |
| q19 | graph_drd | 0.333 | 0.333 | +0.000 | 9 | 9 | 0 | 0 |
| q20 | graph_applicability | 0.300 | 0.300 | +0.000 | 16 | 16 | 0 | 0 |
| q21 | graph_applicability | 0.182 | 0.182 | +0.000 | 24 | 24 | 1 | 1 |
| q22 | graph_hierarchy | 0.800 | 0.733 | -0.067 | 17 | 17 | 0 | 1 |
| q23 | graph_hierarchy | 0.625 | 0.625 | +0.000 | 26 | 26 | 5 | 5 |
| q24 | graph_by_name | 0.077 | 0.000 | -0.077 | 10 | 14 | 0 | 5 |
| q25 | graph_by_name | 0.500 | 0.500 | +0.000 | 10 | 10 | 0 | 0 |
| q26 | graph_by_name | 0.364 | 0.364 | +0.000 | 12 | 12 | 3 | 5 |
| q27 | graph_negative | 0.300 | 0.300 | +0.000 | 3 | 3 | 0 | 0 |
| q28 | graph_negative | 0.429 | 0.286 | -0.143 | 32 | 46 | 6 | 16 |
| q29 | graph_negative | 0.300 | 0.300 | +0.000 | 24 | 24 | 0 | 0 |

Dilución: de 501 cláusulas entregadas en 202, **49 son de documentos nuevos** y **77 no tienen
juicio** (18 documentos). Las consultas que más reciben: q08 (18 nuevas de 30), q13 (9 de 13) y q28
(6 de 46). Pares sin juzgar para el brief 3, sin juzgar: `data/groundtruth/retrieval/annotation/s19_promotion/unjudged_pairs.json`
(77 pares `query_id`, `canonical_doc_id`, `section_number`). Datos completos: `data/diagnostics/s19b/m1_compare.json`.

## M2 · Latencia del `db` y plan

29 consultas × 5 repeticiones tras una descartada, `defaults`:

| base | mediana | p95 | máx |
|---|---|---|---|
| `rag_ecss` (26) | 53,4 ms | 121,6 ms | 159,3 ms |
| `rag_ecss_202` | 62,7 ms | 251,8 ms | 273,6 ms |

`EXPLAIN ANALYZE` del canal vectorial (coseno exacto, top 30): `Seq Scan` + ordenación top-N en las
dos; 133 ms con 13.695 chunks y 245 ms con 69.141 (el plan de 202 usa `Gather Merge` con dos
trabajadores). Decisión 5 cumplida: sin índice.

## M3 · Smoke de `/search`

Tres preguntas fijas, `k = 10`, modo `vector`, en proceso contra `rag_ecss_202`: la lista está en
`S19-uat-2.md`, con `verdict = pending` en `records.jsonl` (3 registros, `S19-2-search-q1..q3`).

## Coste real

- Dos pasadas completas de embeddings de 69.141 chunks y 10,5 M de tokens: **~0,42 USD**.
- Una tercera, **cortada por el tope de 10 minutos del comando** y sin guardar nada (el paso no
  reanuda): hasta ~0,2 USD sin cuantificar. Error mío: debí lanzarla en segundo plano desde el
  principio.
- Consultas de embeddings (M1, M3): < 0,001 USD. Sin generación.

## Otras desviaciones

- **Puerta de aceptación.** `accepted.py gate` sigue en `OPEN` hoy: su identidad toma la huella del
  corpus del golden set (`ab3fce8b5cb1a0d4`), no la de los artefactos del disco. El brief decía que
  se quedaría `CLOSED`. Cerrará cuando la pila sirva `rag_ecss_202` (su huella en base es otra) o
  se reetiquete el golden set; no se ha tocado `accepted.json`.
- La caché `data/pdf_text/` se sembró con 171 ficheros de `data/diagnostics/s18c/pdf_text`; los 31
  documentos de origen PDF se extraen de `data/raw/` al medir.
- `.env` (no leído) lleva ahora `SERVED_DB=rag_ecss` y `SERVED_PROCESSED_DIR=./data/processed.s18-26`,
  de modo que el stack levantado sigue sirviendo los 26 con sus artefactos.
- `data/processed.s19-pre-nul/` es la copia de los artefactos de 202 antes del arreglo del NUL; se
  puede borrar.
