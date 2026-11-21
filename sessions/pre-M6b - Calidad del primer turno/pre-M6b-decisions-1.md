# pre-M6b — Decisiones del brief 1: instrumento de calidad del primer turno

> **Sin coste de LLM y sin UAT** (no cambia el producto). Detectores deterministas P1, P2, P3, P5 y
> P6 sobre las 26 candidatas guardadas (`candidates_20261106T135312Z.json`) y su concordancia con la
> revisión. Artefacto: `data/groundtruth/generation/quality/quality_20261106T135312Z_20261114-130451.md`
> (y `.json`), no commiteado.

---

## 1. Hecho

- **Módulo** `corpus/groundtruth/generation/quality.py`, junto a los arneses de generación (I1).
  Funciones puras sobre el JSON de `QueryResponse`; los `[n]` se reconstruyen agrupando
  `retrieved_context` por cláusula en orden de primera aparición, como `group_by_clause`
  (comprobado: 0 discrepancias con `citations` en las 26). CLI que lee las candidatas más recientes,
  los veredictos de su revisión, el golden set y el export de cláusulas (~35 s), y escribe informe y
  JSON nuevos.
- **Detectores**, cada uno con casos y evidencia (afirmación, `[n]`, texto): P1 (I2), P2 (I3), P3
  (I4), P5 (I5), P6 (I6). Definiciones en `ARCHITECTURE.md` §5, «Medir la generación».
- **Informe** (I7): por patrón, casos y respuestas; aciertos sobre lo atribuido por la revisión;
  aprobadas marcadas que la revisión **sí** nombra como defecto menor (no son falsos positivos); y
  aprobadas marcadas que no nombra (falsos positivos). Más el reparto de P2 y la cobertura de lista
  de cada cláusula citada.
- **Rutas:** `CATALOG_DIR` y `GENERATION_QUALITY_DIR` en `corpus/paths.py`; `scripts/catalog.py`
  usa la misma definición en vez de la suya.
- **Tests:** `tests/corpus/test_generation_quality.py`, 17 casos (positivo y negativo por patrón,
  ítems de lista y tabla, concordancia y lecturas acotadas).

### Lo que el brief no fijaba y decidí

- **Atribución de la revisión como dato del módulo** (`REVIEW_ATTRIBUTION`), copiada de la tabla de
  `pre-M6b-resumen.md` §1. Los veredictos se leen del `verdicts.json` de la revisión.
- **P1, qué es un ítem.** El brief dice «ítems `a.`, `b.`, … o filas de tabla». En el verbatim los
  marcadores de letra no existen (se pierden al parsear, `CLAUDE.md`, Identidad), así que un ítem
  es: una fila de tabla (la fila empieza donde se repite la etiqueta de la primera columna), una
  línea bajo un *lead-in*, o, **solo en la cláusula de contenido de un DRD (`X.2.1`)**, cada
  requisito, porque ahí los requisitos `<n>a`, `<n>b` son la plantilla. El bloque «Expected output»
  y las matrices de aplicabilidad (`APPLICABILITY_MATRICES`) no cuentan: una matriz se consulta,
  no se enumera.
- **P1, «enumera»:** cubre ≥ 2 ítems. Una sola mención no presenta la lista.
- **P1, matiz de lista parcial:** «e.g.», «for example», «for instance», «among others», «among
  them», «inter alia», «example(s)», «some of», «etc.», fuera de comillas. **«including» y «such as»
  no**: en la primera pasada desactivaban q17, porque aparecen dentro de los requisitos
  parafraseados («including databases and data files»), no como matiz de la respuesta.
- **P2, qué hueco toca qué cláusula:** el golden set juzga cláusulas por consulta, no por aspecto.
  Un hueco casa con un juicio relevante si la mitad de las palabras de su aspecto están en la
  justificación, la cita de evidencia o los títulos de la cláusula; decide la cláusula de mejor
  puntuación. «Llegó al contexto» se mide con la **cita de evidencia** del juicio, no con la
  cláusula: así se ve la cláusula que entra recortada (q20: el anexo R entra sin la fila de
  5.5.3.2). Esa distinción va en el detalle (`clause_partial`); la clase sigue siendo la del brief.
- **P5:** los ítems pueden venir en la misma afirmación tras la cita o en la siguiente si cita la
  misma cláusula. Si la cita no está como *lead-in* en el verbatim, cuelga si no le sigue texto.
- **P6:** una cita mostrada aparte (`— “tramo” [n]`) repite si la mitad de sus palabras ya está en
  su afirmación; también la misma cita en dos afirmaciones seguidas o dos veces en una.
- **Lecturas acotadas en el informe:** P1 solo en plantillas (DRD y tablas) y P2 solo en su clase de
  retrieval, al lado de la lectura entera.

**Transparencia sobre el ajuste:** los umbrales (0,5 en cobertura, palabras comunes, aspecto y
repetición) se fijaron antes de mirar resultados y no se tocaron. Tras la primera pasada cambié tres
cosas de P1, cada una con su porqué y no por caso: la lista de matices (ver arriba), requisitos como
ítems solo en DRD, y fuera las matrices. Con 26 respuestas, cualquier ajuste más se ajustaría a ellas.

---

## 2. Línea base y concordancia

26 respuestas, 9 aprobadas.

| lectura | casos | respuestas | atribuidas | detectadas de las atribuidas | aprobadas marcadas que la revisión nombra | falsos positivos (aprobadas no nombradas) |
|---|---|---|---|---|---|---|
| P1 | 25 | 19 | q01, q17, q18, q27 | **4 / 4** | — | q02, q04, q10, q11, q15, q19, q25 |
| P1 (template) | 16 | 14 | ídem | **4 / 4** | — | q04, q11, q15, q19 |
| P2 | 12 | 11 | q01, q20, q24 | **3 / 3** | — | q04, q15, q25 |
| P2 (`in_corpus_not_injected`) | 4 | 4 | ídem | 2 / 3 (q20, q24) | — | — |
| P3 | 3 | 3 | q12, q22 | **2 / 2** | — | — |
| P5 | 2 | 1 | q09, q25 | 1 / 2 (q09) | — | — |
| P6 | 4 | 4 | q02, q10, q12, q24 | **4 / 4** | q02, q10 | — |

### Por patrón

- **P3 — fiable.** q12 (M-ST-80C, `in_corpus_injected`: la cláusula 6.3 estaba en contexto) y q22
  (Q-ST-20C §5.4.2, no inyectada). Marca además **q16** (delega «as defined in ECSS-Q-ST-10»,
  indexado y no inyectado): la revisión la rechazó por responder a la pregunta vecina (P7), pero es
  un P3 real que no se le atribuyó.
- **P6 — fiable.** Las cuatro son la única cita mostrada aparte de las 26: en esta muestra, P6 es
  exactamente «cita mostrada aparte». Solapamiento con la afirmación entre 4/7 (q02) y 6/6 (q24).
- **P5 — fiable en lo que define.** q09 sale con dos citas ([15] «addressing the following
  aspects:», [18] «…of the following information:»); las otras citas que acaban en *lead-in* (q02,
  q10, q11, q19, q23, q27) traen sus ítems y no se marcan. **q25 no sale por definición:** la
  fórmula de margen de memoria llega en la viñeta siguiente; es una lista **partida**, no perdida,
  y la revisión la aprobó con esa nota menor.
- **P2 — fiable en su clase de retrieval, orientativo en la de generación.** Reparto de los 20
  huecos `not_in_material`:

  | clase | huecos | respuestas |
  |---|---|---|
  | `in_corpus_not_injected` (retrieval) | 4 | q05, q12, q20, q24 |
  | `in_corpus_injected` (generación) | 8 | q01, q04, q06, q09, q15, q24, q25, q26 |
  | `no_relevant_match` | 8 | q05, q11, q13 ×2, q17, q22, q25, q29 |

  De los 4 de retrieval: q20 (el anexo R entra recortado, sin la fila de 5.5.3.2, `clause_partial`;
  el mejor juicio, E-HB-40A 4.2.5, no entró), q24 (la entrega del SCF está en Q-ST-80C 6.2.4.x, no
  inyectadas), q12 (M-ST-80C 5.1 / A.2.1) y q05 (M-ST-40C §E.2.1, el contenido del SCF). Los 3 falsos
  positivos en aprobadas son todos `in_corpus_injected`, y uno es exactamente lo que la revisión
  confirmó como honesto (q04: los criterios de «warranted» solo existen como nota informativa).
  **Que el material relevante estuviera en contexto no dice que respondiera al aspecto**: la clase
  de generación es una señal para revisar, no un fallo. q01 sale como `in_corpus_injected` por P.2.1,
  pero su fallo real (Table A-1 recortada) lo ve P1, no P2.
- **P1 — orientativo.** Detecta las 4, pero marca 19 de 26 respuestas y 7 aprobadas (4 en la
  lectura `template`: q04, q11, q15, q19). La cobertura no separa: q19 (aprobada) cubre 30/41 del
  SVerP y q18 (rechazada) 41/62 del SPAP; q11 (aprobada) 16/32 del SRS y q27 (rechazada) 15/36 del
  SDD. Qué omisión importa depende de la pregunta, y eso es juicio. Sirve como lista de cobertura por
  cláusula para la revisión del brief 4, no como puerta.

### No detectable sin LLM (queda para la revisión)

- **P4** (hueco que contradice la respuesta o repite la pregunta): q05, q26, q29.
- **P7** (contexto informativo mal leído, cláusula fuera de contexto, pregunta vecina): q07, q13, q16.
- **Dos rechazos sin patrón en la tabla del resumen:** q03 (omite las filas III→C/D y IV→D de la
  Table D-1 citada, y una frase rota alrededor de una cita) y q06 (concluye que los objetivos de B y
  C se acuerdan, contra la tabla de cobertura de E-ST-40C). q03 es un P1 sobre una tabla que la
  respuesta apenas enumera (0/11 en D.1, así que P1 no la marca); q06 es P4/P7.

---

## 3. Recomendación de CC sobre los briefs 2–4 (no implementada)

Lo que pesa es cuántos rechazos caerían si se arreglara **solo** ese patrón, mirando las notas de
la revisión:

| patrón | rechazos donde es el motivo único o principal | techo de la tasa |
|---|---|---|
| P1 | q17, q18, q27 (q01 también lleva P2; q03 es P1 sin atribuir) | +3 a +4 |
| P4 | q26 (q05 y q29 llevan además relleno o mala lectura) | +1 a +2 |
| P3 | q22 (q12 lleva además desvío de tema) | +1 |
| P2 | ninguno solo por la redacción: q20 y q24 se rechazan porque **no responden**, y decir «no lo recuperé» las haría honestas, no útiles | 0 por redacción |
| P5, P6 | ninguno: q09 cae también por otras cosas; q02 y q10 están aprobadas | 0 |

**Orden recomendado: 2 → 4 → 3.**

1. **Brief 2 (P3, P5, P6) primero, sin cambio**: barato, determinista, medible con estos detectores
   y, si la validación y la composición se pueden volver a aplicar sobre lo guardado, verificable
   sin pasada real; no lo he comprobado (el payload guarda las afirmaciones servidas, no el
   `GenerationOutput` crudo). Mueve poco la tasa (+1, q22), pero quita ruido que distrae a la
   revisión del brief 4. **P3 necesita una decisión de producto antes**: qué se sirve cuando el
   destino está indexado (¿hueco `not_in_material`, afirmación con su cita, o `delegated` con el
   destino marcado como indexado?). En q12 la cita delegada es la respuesta normativa central.
2. **Brief 4 (P1, P4) antes que el 3**: tiene el techo más alto (hasta +5) y es donde está el valor
   de producto (las plantillas DRD son preguntas frecuentes). P1 se mide con la cobertura por
   cláusula de este instrumento como apoyo, pero la puerta es la revisión. Coste: una pasada real y
   una revisión.
3. **Brief 3 (P2) reducido a la redacción honesta del hueco**, como contrato («no lo encontré en lo
   recuperado» frente a «no está en el corpus»), sin esperar que mueva la tasa. Lo que convertiría
   q20 y q24 en aprobables es **retrieval** (la fila de la matriz R.2 para q20, el DRD del SCF para
   q24), que es otra variable y queda fuera de esta sesión salvo que el chat decida otra cosa.

---

## 4. Parado y pendiente

- **Decisión de producto para P3** (qué servir en un `delegated` a un indexado): chat, antes del
  brief 2.
- **P1 como puerta**: no; orientativo. Reabrir solo con un criterio de «qué ítems pide la pregunta»
  que no sea léxico.
- **Atribución de q03 y q06** a un patrón: la revisión no la dio; propuesta arriba (P1 y P4/P7).
