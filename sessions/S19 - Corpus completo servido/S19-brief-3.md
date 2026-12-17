# S19 · Brief 3 — Conjuntos de evaluación sobre los 202 (#18–#22)

**Rama:** `s19-corpus-servido`, sobre `cff9911`. **Dos partes con una parada en medio:**
la anotación la hace el chat con subagentes aislados. Un commit al final de la parte B, con push.
**Coste:** 0 USD de generación. Solo los embeddings de las consultas del arnés (< 0,01 USD).

## Veredicto del brief 2

- Brief 2: **ok**. Las guardas pasan; G1 (16) y la puerta `OPEN` quedan aceptadas como desviaciones.
- **Coste:** se declararon 0,21 USD y se gastaron 0,42–0,62. La segunda pasada estaba aprobada; la
  tercera, cortada, no. **Regla desde ahora:** una pasada de más de 5 minutos se lanza en segundo plano y
  se reanuda o se reutiliza, nunca se relanza entera.
- **Preguntas de UAT cambiadas sin declararlo:** una pregunta fijada en un brief se ejecuta literal. Si
  hay que cambiarla, se declara en decisions.
- Veredictos de UAT en `S19-uat-2.md` (q1 `partial`, q2 `ok`, q3 `ok`). Este commit los transcribe a
  `records.jsonl`.
- `data/processed.s19-pre-nul/` se puede borrar, pero **solo con aprobación de Salva**: no lo borres en
  este brief.

## Objetivo

Que la evaluación cubra el corpus que se va a servir. Golden set v4 sobre la huella `6ad0d64cd2977082`,
abstención v3 de al menos 20 casos verificados y un conjunto multiturno propio. Al final, la medición de
retrieval sobre `rag_ecss_202` sale `VALID`.

---

## Parte A — CC prepara y para

**A1 · Protocolo 1.3** (`corpus/groundtruth/retrieval/protocol.md`). Lo que no cambia, se mantiene:
juicio binario por cláusula, cita literal de evidencia y búsqueda en el corpus entero. Lo nuevo:
- Campo opcional **`essential: bool`** en los juicios relevantes de las consultas nuevas (#19): sin esa
  cláusula, la respuesta queda incompleta o es errónea.
- Estratos nuevos:

| Estrato | Qué es |
|---|---|
| `formula` | La respuesta está en una ecuación con texto (OMML → LaTeX), no en una ecuación imagen |
| `table_values` | La respuesta es un valor de una tabla con texto |
| `table_image` | **Sonda.** La respuesta está en una tabla que en el DOCX es una imagen (#83). Lleva `expected_limit: values_not_in_text` |
| `figure` | La respuesta depende de una figura y su pie |
| `new_domain` | Pregunta genérica de un dominio que los 26 no cubrían (térmico, estructuras, EEE, materiales, mecanismos, propulsión…) |
| `explanatory` | «Cómo funciona» o «por qué»: confirma `bounded` (#20) |
| `multi_turn_topic_change` | Tres turnos; el tercero cambia de tema (#21) |

  Los estratos `names_standard_xref` y `multi_turn` ya existen; reciben consultas nuevas.

**A2 · Re-etiquetar v3:** cuenta las claves `(documento, cláusula)` de los 1.203 juicios presentes en
`data/processed/` y las 683 citas literales en su cláusula. Debe dar 1.203/1.203 y 683/683; si no, para.
Todavía no cambies la huella del fichero: la v4 la cambia al importar.

**A3 · Censo de #83 (medir, sin reparar):** en los 171 Word, las tablas y figuras cuyo pie dice «Table»
y cuyo contenido es una imagen. Por documento: cuántas hay y cuántas palabras del PDF caen en esas
páginas sin estar en los chunks. Tabla en decisions y, en el workspace, una lista de 10 candidatas
para la sonda `table_image`.

**A4 · Workspace** `data/groundtruth/retrieval/annotation/v4-ws/` (no commiteado):
- export de cláusulas de los 202 (`clauses --out`), el mismo filtro que la ingesta;
- `existing_queries.json` (las 29 de v3) y `protocol.md` 1.3;
- `unjudged_pairs.json` de `s19_promotion` (77 pares) y las 10 candidatas de A3;
- **`targets.json`** con las cuotas de abajo;
- `abstention/`: el workspace de verificación ciega (`RUNBOOK` §15–16) con los 9 casos de v2, para
  reverificar a03, a04 y a06 contra los 202, y un hueco para los casos nuevos.

**Cuotas de consultas nuevas (22):**

| Estrato | n | Notas |
|---|---|---|
| `formula` | 3 | |
| `table_values` | 3 | |
| `table_image` | 1 | ECSS-Q-ST-30-11C: «What are the derating rules for ceramic capacitors?», literal |
| `figure` | 2 | |
| `new_domain` | 3 | Una, literal: «What thermal control coatings are used for spacecraft radiators and what are their absorptance and emittance?» |
| `explanatory` | 2 | |
| `names_standard_xref` | 2 | En dominios nuevos; sube n a 4 (#22) |
| `multi_turn` | 3 | Tres turnos, el mismo tema |
| `multi_turn_topic_change` | 3 | |

Además, un estrato no puede tener todas sus consultas en un mismo documento, y al menos 8 consultas
deben tener la respuesta en los 176 documentos nuevos.

**Abstención v3 (≥ 20 casos, #18):**
- Se quedan los de v2 que la verificación ciega mantenga.
- a08 se queda siempre (#23).
- Nuevos hasta llegar a: 4 `out_of_domain`, 8 `out_of_corpus` y 9 `false_premise`. Los `out_of_corpus` y
  los `false_premise` solo entran con verificación ciega contra los 202, con la confianza `high`.

**Para.** Escribe en `S19-decisions-3.md` la parte A (A2 y A3) y avisa: el chat anota.

---

## Lo que hace el chat entre las dos partes

Un subagente nuevo por tarea, que solo ve el workspace, comprobado con `diff`:
1. Fase 1: propone las 22 consultas; el chat las aprueba.
2. Fase 2: juicios y `essential` de las aprobadas.
3. Modo B sobre los 77 pares.
4. Revisión de los juicios de q12 y q14 (#19).
5. Relocalizar las 3 citas de `graph_targets` (q20-g1, q20-g2, q21-g1) en su tabla de anexo.
6. Verificación ciega de la abstención.

El resultado vuelve al workspace.

---

## Parte B — CC importa y mide

**B1 · Importar:** `golden extend` → golden set **v4**, huella `6ad0d64cd2977082`, protocolo 1.3. Los
juicios de q12/q14 revisados entran como `review` con su motivo, sin borrar el juicio anterior.
`graph_targets.json` con las 3 citas corregidas. `abstention_set.json` v3.

**B2 · Medir:** arnés de retrieval, `defaults` sobre `rag_ecss_202`, hasta `VALID` (cada ronda de pares
sin juicio vuelve al chat en modo B). Reporta p@k y R@k por estrato, y por separado:
- las consultas del CORE (v3, con 26/202);
- `names_standard_xref` con n = 4 (#22);
- `explanatory` con `bounded` frente a `orphans` (#20);
- la contaminación en `multi_turn_topic_change`: cláusulas entregadas en el turno 3 que solo son
  relevantes para el tema anterior (#21).

**B3 · Puerta:** con la huella nueva en el golden set, `accepted.py gate` debe salir `CLOSED`. Compruébalo.

## Guardas preregistradas

- **G0:** `rag_ecss`, `rag_ecss_202`, `accepted.json` y `data/processed/` sin cambios.
- **G1:** las 1.203 claves y las 683 citas de v3 siguen válidas (A2).
- **G2:** cada consulta nueva tiene al menos un relevante con cita literal que el importador valida. Cada
  caso de abstención nuevo tiene su verificación con confianza `high`.
- **G3:** la medición final es `VALID`.
- **G4:** v4 cumple las cuotas de A4.

Si una falla, para y reporta.

## Entregables

- `S19-decisions-3.md`: A2, A3, la composición de v4 y la abstención v3 (qué casos salen y por qué),
  las tablas de B2 y el coste.
- Sin UAT: el producto servido no cambia.
- §0 de `ARCHITECTURE.md` (golden set, abstención, retrieval de referencia, puerta `CLOSED`), RUNBOOK
  §13 con el protocolo 1.3 y CHANGELOG.
- Un commit (`feat: …`, `closes #18`, `closes #19`, `closes #20`, `closes #21`, `closes #22`) y push. #18
  queda cerrada en su parte de conjuntos; la re-aceptación va en el brief 4.

## Qué NO hacer

- No anotar ni juzgar nada desde CC: lo hacen los subagentes del chat.
- No generar respuestas.
- No cambiar defaults de retrieval aunque B2 sugiera algo.
- No reparar #83.
