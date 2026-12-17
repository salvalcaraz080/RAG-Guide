# S19 · Decisiones del brief 3 — Conjuntos de evaluación sobre los 202

**Parte A (CC prepara)** y **parte B hasta la primera medición**. Coste: 0 USD de generación;
embeddings de las consultas del arnés < 0,01 USD.

Antes de empezar: `data/processed.s19-pre-nul/` borrada con la aprobación de Salva, y los veredictos
de `S19-uat-2.md` transcritos a `records.jsonl` (q1 `partial`, q2 `ok`, q3 `ok`; 0 `pending` en S19).
Las preguntas q1 y q3 del brief 2 no eran las que fijaba el brief y no lo declaré: queda reconocido
aquí, y las dos originales entran literales en las cuotas de v4.

## A1 · Protocolo 1.3

`corpus/groundtruth/retrieval/protocol.md` pasa a 1.3. El criterio no cambia (los juicios de 1.0–1.2
siguen valiendo). Nuevo: la extensión de 202 documentos (22 consultas desde `q30`, siete estratos
nuevos), `essential` opcional en los relevantes de las consultas nuevas y
`previous_topic_relevant` en `multi_turn_topic_change` (sin él, la contaminación del turno 3 de
#21 no se puede medir: hace falta saber qué es relevante del tema anterior), y
`expected_limit: values_not_in_text` en `table_image`. El código del importador (versión, estratos,
esquema) se actualiza en la parte B; hasta entonces el protocolo 1.2 sigue siendo el del código.

## A2 · Re-etiquetar v3 sobre los 202

`scripts/archive/s19_relabel_check.py`, sobre el `golden_set.json` en disco y el export de
`data/processed/` (huella `6ad0d64cd2977082`; el golden set sigue con `ab3fce8b5cb1a0d4`):

| | Resultado |
|---|---|
| Claves `(documento, cláusula)` de los 1.203 juicios presentes en el export | **1.203 / 1.203** |
| Citas literales de los 683 relevantes encontradas en su cláusula | **683 / 683** (todas por la normalización del validador, ninguna solo sin puntuación) |

G1 pasa. El fichero no se ha tocado.

## A3 · Censo de #83 (medido, sin reparar)

`scripts/archive/s19_image_table_census.py` sobre los 171 documentos de origen Word. Una «tabla
imagen» es un pie de estilo `Caption*` que empieza por «Table» y al que sigue, a menos de dos
párrafos, un gráfico (`[Figure (…)]`). Las páginas se localizan por las palabras del título del
pie (sin el número: el procesador de textos y el PDF numeran distinto) y se descartan las páginas
de índice. Las palabras son las del PDF de esas páginas que no están en ningún chunk del documento
(huella de 4 palabras del oráculo): **cota alta**, porque la página puede perder también texto que
no es de la tabla.

**41 tablas imagen en 15 documentos; 35 localizadas en el PDF; 1926 palabras del PDF sin chunk en sus páginas.**

| Documento | Tablas imagen | Localizadas en el PDF | Palabras del PDF sin chunk en esas páginas |
|---|---|---|---|
| ECSS-Q-ST-30-11C Rev.2 | 11 | 11 | 521 |
| ECSS-E-HB-20-01A | 4 | 4 | 415 |
| ECSS-Q-ST-70-40C | 1 | 1 | 266 |
| ECSS-E-HB-10-03A | 3 | 3 | 224 |
| ECSS-E-HB-20-02A | 1 | 1 | 151 |
| ECSS-Q-ST-70-12C Rev.1 | 2 | 2 | 111 |
| ECSS-E-HB-20-05A | 7 | 6 | 71 |
| ECSS-E-ST-50-05C Rev.2 | 1 | 1 | 64 |
| ECSS-E-HB-20-06A | 3 | 3 | 41 |
| ECSS-Q-ST-70-39C | 1 | 1 | 34 |
| ECSS-E-ST-20-08C Rev.2 | 2 | 1 | 20 |
| ECSS-E-HB-50A | 1 | 1 | 8 |
| ECSS-E-HB-32-23A Rev.1 | 1 | 0 | 0 |
| ECSS-E-HB-40-01A | 2 | 0 | 0 |
| ECSS-E-ST-70-31C | 1 | 0 | 0 |

Tres documentos tienen tablas que no se localizan (E-HB-32-23A Rev.1, E-HB-40-01A, E-ST-70-31C): el
título del pie no aparece en la capa de texto del PDF. Un pie `<<deleted>>` no se localiza a
propósito. Los otros 156 documentos Word no tienen ninguna.

**Diez candidatas para la sonda `table_image`** (las que más palabras pierden, una sola tabla de
derating, sin pies retirados), en `table_image_candidates.json` del workspace:

| # | Documento | Cláusula | Pie | Página PDF |
|---|---|---|---|---|
| 1 | ECSS-Q-ST-70-40C | 10.4 | Table 101: Classification of imperfections in Brazing joints (the classification of imperf | 28 |
| 2 | ECSS-E-HB-20-01A | 10.4.1.2 | Table 91: Average values of the main SEY parameters for all “as built” (mentioned, “Before | 109 |
| 3 | ECSS-E-HB-10-03A | 6.5.1 | Table 64: Typical mapping of the functional test phases with regard to test configuration | 99 |
| 4 | ECSS-E-HB-20-02A | 3.8.3.3.2 | Table 42: GEO eclipse cycles | 24 |
| 5 | ECSS-E-HB-20-01A | 10.6 | Table 93: SEY parameters of the SEY curves of Al, Cu, Au and Ag samples | 120 |
| 6 | ECSS-Q-ST-70-12C Rev.1 | 14.3.3 | Table 143: Minimum distance as-manufactured to component pads | 149 |
| 7 | ECSS-E-ST-50-05C Rev.2 | 6.1.3 | Table 612: PCM waveforms and rates for residual carrier modulation | 38 |
| 8 | ECSS-Q-ST-30-11C Rev.2 | 6.9.2 | Table 68: Derating of parameters for capacitors family-group code 01-11 | 36 |
| 9 | ECSS-Q-ST-70-12C Rev.1 | 13.1 | Table 131: Legend of terms | 109 |
| 10 | ECSS-Q-ST-70-39C | C | Table C-1: Inner Defect Calculation | 38 |

La sonda fijada por el brief es la de ECSS-Q-ST-30-11C; las otras son para que el chat sustituya la
que quiera.

## A4 · Workspace

`data/groundtruth/retrieval/annotation/v4-ws/` (no commiteado):

- `clauses/` + `INDEX.md`: 28.666 cláusulas de 202 documentos, huella `6ad0d64cd2977082`, 1.122 filas
  de matrices de aplicabilidad (el mismo export que usa la ingesta).
- `existing_queries.json` (las 29 de v3) y `protocol.md` 1.3.
- `unjudged_pairs.json`: los 77 pares de `s19_promotion`, 14 consultas, en formato modo B, con
  cabecera 1.3 y la huella nueva.
- `table_image_candidates.json`: las 10 candidatas.
- `targets.json`: las cuotas (22 consultas desde `q30`; la sonda `table_image` y una de `new_domain`
  literales), las restricciones del brief y la lista de los 26 documentos primeros, para que el
  anotador sepa cuáles son «nuevos» sin ver ningún ranking.
- `abstention/`: el workspace de verificación ciega (`absence init --workspace`), con los 7 casos
  `out_of_corpus` y `false_premise` de v2 (a03–a09), para reverificar a03, a04 y a06 contra los 202.
  `abstention_new_cases.json`, en la raíz y fuera del workspace ciego, es el hueco para los casos
  nuevos. La sesión ciega debe usar una copia en una carpeta neutra (RUNBOOK §16).


## Parte B · Importación y medición

### Importado

- **Golden set v4:** 51 consultas (29 de v3 + 22), protocolo 1.3, huella `6ad0d64cd2977082`.
  `golden extend` comprueba antes que las 1.203 claves y las 683 citas de v3 siguen en el export
  nuevo y solo entonces toma su huella. 529 juicios nuevos (123 `essential`), 47 de tema anterior
  (`previous_topic`, que no cuentan como juzgados) y 1 a revisión: q39 · E-HB-31-01 Part 6A § 5.5,
  número de sección repetido. La cita de q49 sobre E-U-ST-20C 4.2.5.2 es la cláusula entera.
- **77 pares de s19:** modo B, 6 relevantes. **207 pares de la medición:** modo B, 7 relevantes.
- **Re-juicio de q12 y q14:** nuevo comando `golden rejudge`: el juicio anterior no se toca; el que
  discrepa queda marcado en `review` con el segundo veredicto. q12 coincide en 70 de 89
  (19 discrepancias), q14 en 71 de 74 (3).
- **`graph_targets.json`:** 82 citas comprobadas contra el export, todas presentes, y huella
  `6ad0d64cd2977082`. **No se ha cambiado ninguna cita** (ver abajo).
- **Abstención v3:** **23 casos** (4 `out_of_domain`, 8 `out_of_corpus`, 11 `false_premise`).
  Salen a03 (respondido por E-HB-32-23A A.1), a04 (E-ST-35-03C §12) y a06 (Q-ST-60-15C §5.1); a12
  no entra (E-ST-50-05C §4.3.2).

### Desviación: `a18` fuera, 23 casos y no 24

La verificación ciega de `a18` cita en `closest` un texto como de E-Q-ST-70-01C **§5.1.2.2.2**, que
está en **§5.1.2.2.3**. `absence import` rechaza la respuesta y saca el caso; no se ha corregido ni
repetido la verificación (RUNBOOK §16). El veredicto del verificador (`no`, `silent`, confianza
`high`) no depende de esa cita. Las cuotas del brief (≥ 20; 4/8/9) se cumplen igual. **Decidido por el chat:** queda fuera y la abstención v3 son 23 casos. Motivo: la cita está mal
localizada (§5.1.2.2.2 por §5.1.2.2.3) y el veredicto no depende de ella.

### Las 3 citas de `graph_targets` (q20-g1, q20-g2, q21-g1)

Son las tres `link_quote` de aristas `applicability`: **la fila de la matriz de adaptación es texto
de la cláusula de la matriz** (E-ST-40C R.2; Q-ST-80C D.2), no de la cláusula del cuerpo
(`from_clause`). El export la **cuelga** debajo de `from_clause` («applicability matrix row»), y así
la define el protocolo. Por eso están en el export y nunca en los chunks de `from_clause`; el
troceo no las parte ni las pierde, y en `s18j` ya «faltaban». El importador y `graph_reach` ya las
tratan bien (aristas estructurales). El error era del guardarraíl del brief 1
(`scripts/archive/s19_chunk_guards.py`), que las buscaba en los chunks de `from_clause`: ahora las
busca en la cláusula de la matriz. El protocolo dice lo mismo en una frase nueva.

### B3 · Puerta

`accepted.py gate`: **`CLOSED`** (componente `input_fingerprint`), como pide el brief.

### Guardas

| Guarda | Estado |
|---|---|
| G0 | `rag_ecss` 13.695 chunks (`ab3fce8b5cb1a0d4`), `rag_ecss_202` 69.141 (`6ad0…`), `accepted.json` con el mismo sha256, `data/processed/` sin tocar. |
| G1 | 1.203/1.203 claves y 683/683 citas (parte A, y otra vez al importar). |
| G2 | Los 22 nuevos entran por el importador con sus citas validadas; los 19 casos de abstención con verificación entran con `high` y citas literales. `a18` no entra. |
| G3 | La medición final es `VALID`. |
| G4 | 51 consultas con las cuotas de A4; las 22 nuevas tienen respuesta en los 176 documentos nuevos (17 solo en ellos); ningún estrato con todas sus consultas en un documento. |

### B2 · Medición

La primera pasada salió `INVALID` (207 pares en 22 consultas); el chat los juzgó (7 relevantes) y la
segunda, el 2026-12-16, sale **`VALID`** (G3): `data/groundtruth/retrieval/measurements/measurement_20261216-160355.md`,
`defaults` sobre `rag_ecss_202`, 51 consultas, 0 sin juzgar. Los estratos de 1 a 3 consultas son
indicativos.

| stratum | configuration | n | p@k | R@k | R@k cap | R@k normative | R@candidates | R@candidates cap | unjudged | latency ms |
|---|---|---|---|---|---|---|---|---|---|---|
| names_standard | defaults | 2 | 0.62 | 0.30 | 0.62 | 0.30 | 0.52 | 0.59 | 0 | 577 |
| names_standard_xref | defaults | 4 | 0.33 | 0.25 | 0.41 | 0.25 | 0.12 | 0.20 | 0 | 420 |
| generic | defaults | 2 | 0.63 | 0.54 | 0.63 | 0.61 | 0.66 | 0.66 | 0 | 653 |
| paraphrase | defaults | 2 | 0.38 | 0.10 | 0.38 | 0.08 | 0.16 | 0.19 | 0 | 608 |
| comparative | defaults | 2 | 0.58 | 0.32 | 0.59 | 0.33 | 0.45 | 0.46 | 0 | 676 |
| cross_standard | defaults | 2 | 0.50 | 0.25 | 0.50 | 0.30 | 0.47 | 0.62 | 0 | 997 |
| multi_turn | defaults | 5 | 0.29 | 0.18 | 0.29 | 0.14 | 0.34 | 0.35 | 0 | 829 |
| graph_document_pointer | defaults | 2 | 0.40 | 0.27 | 0.40 | 0.27 | 0.17 | 0.19 | 0 | 373 |
| graph_drd | defaults | 3 | 0.57 | 0.61 | 0.72 | 0.63 | 0.83 | 0.83 | 0 | 366 |
| graph_applicability | defaults | 2 | 0.14 | 0.24 | 0.24 | 0.30 | 0.52 | 0.52 | 0 | 403 |
| graph_hierarchy | defaults | 2 | 0.52 | 0.68 | 0.68 | 0.72 | 0.68 | 0.68 | 0 | 366 |
| graph_by_name | defaults | 3 | 0.43 | 0.32 | 0.43 | 0.32 | 0.59 | 0.59 | 0 | 534 |
| graph_negative | defaults | 3 | 0.47 | 0.30 | 0.55 | 0.37 | 0.55 | 0.55 | 0 | 317 |
| formula | defaults | 3 | 0.60 | 0.21 | 0.60 | 0.23 | 0.50 | 0.51 | 0 | 537 |
| table_values | defaults | 3 | 0.11 | 0.42 | 0.42 | 0.43 | 0.68 | 0.68 | 0 | 532 |
| table_image | defaults | 1 | 0.33 | 0.22 | 0.33 | 0.29 | 0.56 | 0.56 | 0 | 487 |
| figure | defaults | 2 | 0.42 | 0.26 | 0.42 | 0.30 | 0.57 | 0.57 | 0 | 553 |
| new_domain | defaults | 3 | 0.54 | 0.15 | 0.54 | 0.44 | 0.36 | 0.50 | 0 | 639 |
| explanatory | defaults | 2 | 0.68 | 0.35 | 0.68 | 0.35 | 0.52 | 0.52 | 0 | 669 |
| multi_turn_topic_change | defaults | 3 | 0.26 | 0.11 | 0.27 | 0.15 | 0.21 | 0.26 | 0 | 669 |
| **all** | defaults | 51 | 0.43 | 0.30 | 0.48 | 0.33 | 0.46 | 0.49 | 0 | 547 |

#### CORE: las 29 consultas de v3, 26 frente a 202 documentos

| base | p@k | R@k | R@k normativo | sin juzgar |
|---|---|---|---|---|
| `rag_ecss` (26) | 0.475 | 0.348 | 0.366 | 0 |
| `rag_ecss_202` | 0.465 | 0.346 | 0.370 | 0 |

#### `names_standard_xref`, n = 4

| consulta | entregadas | relevantes del set | p@k | R@k | R@k normativo |
|---|---|---|---|---|---|
| q11 | 29 | 35 | 0.207 | 0.171 | 0.188 |
| q12 | 23 | 26 | 0.261 | 0.231 | 0.231 |
| q44 | 10 | 53 | 0.700 | 0.132 | 0.135 |
| q45 | 43 | 15 | 0.163 | 0.467 | 0.467 |

#### `explanatory`: expansión `off` / `orphans` / `bounded`

Las cláusulas entregadas son las mismas en los tres modos (la expansión no decide cuáles llegan), así que p@k y R@k no cambian; cambia cuánto de cada una llega.

| consulta | modo | cláusulas | completas | completitud de chunks | completitud normativa | cortadas | tokens de contexto |
|---|---|---|---|---|---|---|---|
| q42 | bounded | 7 | 5 | 0.531 | 0.500 | 2 | 4093 |
| q42 | off | 7 | 3 | 0.312 | 0.167 | 0 | 2688 |
| q42 | orphans | 7 | 3 | 0.312 | 0.167 | 0 | 2688 |
| q43 | bounded | 9 | 7 | 0.867 | 0.750 | 2 | 5888 |
| q43 | off | 9 | 6 | 0.667 | 0.500 | 0 | 4587 |
| q43 | orphans | 9 | 6 | 0.667 | 0.500 | 0 | 4587 |

#### `multi_turn_topic_change`: contaminación en el turno 3 (#21)

| consulta | entregadas | relevantes del tema nuevo | solo del tema anterior | otras | R@k |
|---|---|---|---|---|---|
| q49 | 11 | 7 | 1 | 3 | 0.156 |
| q50 | 20 | 3 | 0 | 17 | 0.167 |
| q51 | 14 | 0 | 4 | 10 | 0.000 |

Cuota media de cláusulas entregadas que son del tema anterior: 0.13.

**Lectura, sin cambiar ningún default:**

- **CORE (#18):** con los pares juzgados, los 202 no empeoran las 29 consultas de v3 (R@k 0,346
  frente a 0,348). La cifra de 0,339 del brief 2 era la de una medida con pares sin juzgar.
- **`names_standard_xref` (#22):** con n = 4 es p@k 0,33 y R@k 0,25; q45 entrega 43 cláusulas y
  acierta poco (p@k 0,16). No se ha medido otra configuración de routing.
- **`bounded` (#20):** en las dos consultas explicativas `orphans` no añade nada sobre `off`;
  `bounded` sube la completitud normativa (0,17 → 0,50 y 0,50 → 0,75) por 1.300 a 1.400 tokens más.
  Apoya mantener `bounded`, con n = 2.
- **Cambio de tema (#21):** 0,13 de las cláusulas del turno 3 son solo del tema anterior. Lo grave es
  q51: ninguna de sus 14 cláusulas es del tema nuevo (4 son del anterior), y en q50 hay 17 de 20 que
  no son ni del nuevo ni del anterior. La decisión sobre reescritura de la query queda para el chat.
- **`new_domain`** tiene el R@k más bajo de los estratos nuevos (0,15), porque sus consultas tienen
  muchas cláusulas relevantes (28 a 78); con el tope, R@k cap 0,54.

### Coste

0 USD de generación; embeddings de las consultas del arnés y del informe de expansión, < 0,01 USD.

### Cierre de issues

`closes #18`–`#22`. #18 cierra en su parte de conjuntos; la re-aceptación va en el brief 4. #19 pedía
también consultas condicionales: v4 no trae un estrato `conditional` (no estaba en las cuotas del
brief); solo `essential` y la revisión de q12/q14.

### Discrepancias de q12 y q14

| consulta | cláusula | juicio en el set | segundo juicio | motivo del segundo |
|---|---|---|---|---|
| q12 | ECSS-M-ST-80C § 5.2.1.2 | sí | no | Details of defining the risk management policy, not needed to answer how software risks are identified and fed in. |
| q12 | ECSS-M-ST-80C § 5.2.2.1 | sí | no | Purpose statement with example risk items, not specific enough to be used for the software question. |
| q12 | ECSS-M-ST-80C § 5.2.2.3 | sí | no | Detailed risk assessment task; the answer needs only identification, handling and feeding into the process. |
| q12 | ECSS-M-ST-80C § 5.2.3.2 | sí | no | Detailed acceptance-decision task not needed for the question. |
| q12 | ECSS-M-ST-80C § 5.2.3.4 | sí | no | Detailed acceptance recommendation task not needed for the question. |
| q12 | ECSS-M-ST-80C § 5.2.4.3 | sí | no | Detailed formal acceptance submission task not needed for the question. |
| q12 | ECSS-M-ST-80C § 6.1 | sí | no | General considerations on risk management within project management; not specific to software risk input. |
| q12 | ECSS-M-ST-80C § 6.4 | sí | no | General risk visibility and decision making; not needed for the software question. |
| q12 | ECSS-M-ST-80C § B.2.1 | sí | no | DRD content of the risk management plan; too detailed for the question. |
| q12 | ECSS-M-ST-80C § C.2.1 | sí | no | DRD content of the risk assessment report; too detailed for the question. |
| q12 | ECSS-M-ST-80C § 6.3 | sí | no | Life-cycle considerations of risk management in general; not about software risks. |
| q12 | ECSS-Q-ST-80C § 6.2.9.6 | no | sí | It requires updating the security analysis at each milestone to confirm software security risks, part of their identification and follow-up. |
| q12 | ECSS-Q-ST-80C § 6.2.10.2 | no | sí | It defines the risk treatment measures for security sensitive software referenced by 6.2.9.4 as the means to mitigate security risks. |
| q12 | ECSS-Q-ST-80C § 6.3.7.1 | no | sí | It covers acceptance of residual software security risks by the customer, a step in handling software risks. |
| q12 | ECSS-Q-ST-80C § 6.2.3.2 | no | sí | It lists the measures used to handle critical software, which clause 6.2.2.4 references as the means to mitigate software risks. |
| q12 | ECSS-Q-ST-80C § 6.2.9.7 | no | sí | It describes how software-level security findings are passed up for integration at system level, relevant to how software risks feed higher-level processes. |
| q14 | ECSS-E-ST-70-01C § 3.2.2 | sí | no | Bare definition of OBCP; says nothing about what the flight software must provide. |
| q14 | ECSS-E-ST-70-01C § 4.1 | sí | no | One-line concept of OBCP with no flight software provisions. |
| q14 | ECSS-E-ST-70-01C § 4.3 | sí | no | OBAP/OBOP typology and lifecycle; only points elsewhere for on-board accommodation. |
| q12 | ECSS-Q-HB-80-03A § 5.2.4 | no | sí | It explains how Q-ST-80C handles risks of critical software through specific engineering and PA measures. |
| q12 | ECSS-M-ST-80C § 4.2 | sí | no | Generic narrative of risk management principles; the process steps are covered more usably elsewhere. |
| q12 | ECSS-M-ST-80C § A.2.1 | sí | no | DRD content of the risk management policy document; too detailed for the question. |
