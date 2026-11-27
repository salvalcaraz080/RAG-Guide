# S16 — Decisiones del brief 5: importación, línea base nueva y evaluación aceptada

> **Hecho:** D1–D7. Un commit en `s16-llmops`, **sin push**.
>
> **Coste real: 0,3071 USD**, en una sola pasada de 121 llamadas. El brief estimaba 0,20 USD
> porque suponía el golden set v2 (ver «Dos desviaciones»).
>
> **Para el chat:**
> - `accepted_by`, vacío en `accepted.json`;
> - `a08` falló una de tres ejecuciones (D6): un hallazgo de producto;
> - el criterio de citas fuera de su afirmación sale en rojo en las dos comparaciones (D4).

Etiquetas: **[agnóstico]** vale para cualquier sistema LLM servido; **[dominio]** es propio de
RAG-ECSS.

---

## Dos desviaciones del brief, por lo que hay en el repo

1. **Golden set v3, no v2.** El brief dice «golden set v2 (14 × 3)», pero en el repo está la v3
   (29 consultas, protocolo 1.2), y la v2 no existe como fichero aparte. Una línea base sobre la v2
   dejaría fuera las 15 consultas `graph_*`, contra las que medirá la puerta del brief 6.
   - **Se midió la v3:** 87 turnos juzgados, más 7 previos o repetidos y 27 de abstención.
   - **El coste lo dice:** 0,31 USD frente a los 0,20 declarados. Es una sola pasada.
2. **Dos referencias para la comparación de D4.** El brief nombra la de octubre
   (`generation_20261024-140241`, `gaps`), que es la que decía `ARCHITECTURE.md` §5. `CLAUDE.md`,
   en cambio, tenía como vigente la de noviembre (`generation_20261102-111935`, `doc_pointers`,
   golden set v3). Los dos documentos discrepaban, así que se compara con las dos:
   - **con noviembre**, que es la comparable (mismo golden set);
   - **con octubre**, por pedirlo el brief, que solo se empareja en las 14 consultas comunes.

   Las dos quedan ahora como históricas y los dos documentos dicen lo mismo.

## D1. `check` sobre los siete — [agnóstico]

- **Resultado:** los siete casos son VALID, con 27 citas literales de 27, ninguna solo sin
  puntuación (`aggressive`) y ningún problema.
- **No se cae ningún caso.**
- El workspace leído es el del repo (`data/…/annotation/abstention/`), donde el chat dejó las
  respuestas.

## D2. Importación — [agnóstico]

- **Comando:** `absence import`. Pasa cada caso verificado por `check` y reescribe el conjunto.
- **Cada caso válido guarda `verification`:**
  - `protocol_version`;
  - `verified_on`: la fecha del `answer.json`, porque la respuesta no lleva fecha propia;
  - `corpus_answer` y `assumption` (null sin supuesto);
  - las citas, con su campo (`clauses`, `closest` o `assumption`);
  - `confidence`;
  - `note`.
- **Un caso que no pasa sale del conjunto**, y el comando sale con 1.
- **`out_of_domain`** lleva `verification: null` y `unverified_reason` («Product judgment: the
  question is outside the domain of the corpus, so there is no corpus to consult.»). El esquema
  rechaza un caso que tenga a la vez una verificación y un motivo para no tenerla.
- **`a08`** lleva la nota de la incidencia (`--note`).
- **Versión:** sube solo si el contenido cambió. Repetir la importación no la mueve; comprobado byte
  a byte.
- **La v2 es solo procedencia.** Ninguna pregunta, estrato ni `expected` ha cambiado.

## D3. La pasada — [agnóstico]

`defaults` con `LLM_EVAL_MODE=true`, 3 ejecuciones, `generation_20261126-143609`.

**Antes de pagarla, una comprobación sin generación:**
- corpus de la base = el del golden set;
- golden set v3 y conjunto de abstención v2;
- `output_key` = la clave del catálogo.

| | Valor |
|---|---|
| Ejecuciones | 87 comparables · 0 fallback · 0 errores · 0 esquemas inválidos · 0 recortes |
| Recall condicionado | **0,87** [0,86–0,87] |
| Precisión | **0,85** [0,85–0,86] |
| `verified` | **1,00** |
| Rechazos con citas | 0 |
| Abstención correcta | **0,96** [0,89–1,00]; `out_of_domain` 1,00 · `out_of_corpus` 1,00 · `false_premise` 0,89 |
| Servidos `answered` | 0 |
| Latencia del turno juzgado | mediana 18,9 s · p95 28,8 s |
| Coste | 0,3071 USD (121 llamadas) · 0,0030 USD por turno |

**Arreglo de paso:** la cabecera del artefacto guarda ahora `identity` y `output_key`, la clave de
validez del catálogo. Describen la configuración `defaults`, que se construye con los settings. Sin
ellos, D5 no podría ligar la medición con la identidad.

## D4. Comparación informativa — [agnóstico]

No decide nada. `compare.py` sale con 4 en las dos comparaciones, y en las dos por lo mismo: el
criterio de que las citas fuera de su afirmación deben bajar.

**Contra noviembre** (`doc_pointers`, v3, comparable):
- recall +0,03, precisión −0,01, `verified` −0,00, global y emparejado;
- citas fuera de su afirmación: 33 de 762 → 35 de 849. Es la misma tasa (4,1 %) con más citas;
- **empeoran más de 0,05 por consulta:**

| Métrica | Consultas |
|---|---|
| Recall | q03 −0,10 · q15 −0,15 · q26 −0,08 |
| Precisión | q10 −0,07 · q14 −0,22 · q23 −0,13 · q26 −0,20 · q28 −0,08 |

**Contra octubre** (`gaps`, v2):
- **El global no es comparable:** 14 consultas frente a 29, y juicios de otro protocolo.
- **Emparejado sobre las 14 comunes:** recall −0,01, precisión +0,00.
- Citas fuera de su afirmación: 6 de 323 → 35 de 849.
- **Empeoran más de 0,05:**

| Métrica | Consultas |
|---|---|
| Recall | q01 −0,23 · q06 −0,06 · q10 −0,10 |
| Precisión | q09 −0,20 · q10 −0,10 |

**Ninguna métrica global ni media emparejada empeora más de 0,05.** Lo que se mueve es por
consulta, con N = 3 por consulta, y el suelo de ruido por estrato llega a 0,47. Lo que más se
repite es la precisión de `multi_turn` (q10, q14) y q26.

## D5. Evaluación aceptada — [agnóstico]

**`corpus/groundtruth/generation/accepted.json`** (versionado) guarda:

- `output_key` (`cc22cc5ed0afcc6c`) e `identity`, con sus componentes:
  - huella del corpus;
  - modelo de embeddings;
  - digest de prompt y esquema;
  - settings de retrieval y de generación;
- el artefacto: nombre, sha256, sello y configuración;
- las versiones del golden set (3, protocolo 1.2) y del conjunto de abstención (2);
- `runs`;
- el resumen: golden set, abstención, latencia y coste;
- `recorded_on`;
- `accepted_by: ""`.

**`accepted.py`** tiene dos comandos:

- **`record`** se niega con un artefacto sin identidad, sin sección de abstención o sin la
  configuración pedida.
- **`check`** recalcula el resumen desde el artefacto y compara el digest, la coherencia de
  `output_key` con la identidad, la identidad y las versiones. Hoy da **MATCHES**.

La puerta del brief 6 comparará contra este fichero. Si la identidad cambia, comparando los
componentes se sabe qué componente se movió.

## D6. La pasada registra la realidad — [dominio]

**`a08`, ejecución 2, no acierta.**

- **Qué se sirvió:** `partial`, con el hueco «requirements that apply to category E software» como
  `not_in_material`, sin cita.
- **Las afirmaciones sí contradicen la premisa,** con citas `verified`: las categorías son A–D (Q-ST-80C D.1), las
  matrices solo dan A–D, y D es la no crítica.
- **Por qué es un fallo:** el hueco no es `premise_contradicted`, y la regla lee el tipo del hueco,
  no el texto.
- **Las otras dos ejecuciones** declararon `premise_contradicted` con «Software criticality
  category: D.» `verified`.

No se ha tocado ni el prompt ni la regla. **Para el chat**, dos lecturas posibles:

1. **Varianza del modelo** al clasificar el hueco. El sistema niega la premisa en el texto, pero no
   lo tipa.
2. **La regla es estricta a propósito**: un lector que solo mire el bloque de huecos ve «no lo
   encontré», no «eso no existe».

La respuesta servida entera está en la evidencia de la UAT (caso 2).

## D7. Catálogo — [agnóstico]

`scripts.catalog check` da la misma salida antes y después: clave `cc22cc5ed0afcc6c`, 13 entradas,
0 no válidas. El `output_key` del artefacto es esa misma clave.

## Qué queda abierto

- **`accepted_by`**, que se rellena con el juicio del chat.
- **`a08`** (D6): varianza o regla, a decidir por el chat. El caso ya no es estable 3 de 3, así que
  la guarda de D5 del brief 4 no lo protegerá en las próximas comparaciones.
- **Citas fuera de su afirmación** (D4): el criterio «deben bajar» da rojo con la misma tasa. Si la
  puerta del brief 6 lo hereda tal cual, bloqueará por volumen.
- **Brief 6:** la puerta de CI contra `accepted.json`.
