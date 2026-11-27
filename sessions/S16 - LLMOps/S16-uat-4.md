# S16 — UAT del brief 4: casos de abstención

## Cómo se ejecutó

- **Sin stack ni modelo.** El arnés corre sobre un `/query` simulado que devuelve, por pregunta, el
  cuerpo planeado para cada ejecución. El workspace se genera desde `data/processed/`.
- **Script:** `uv run python -m scripts.s16_uat_4 evidence --check-workspace <scratchpad>`, y
  después `records`.
- **Coste: 0.**
- **Evidencia:** `data/groundtruth/generation/runs/uat_s16_4_20261126.json`.
- **Registros:** los 3 `S16-4-*` en `records.jsonl`, `pending`.

## 1. El conjunto y el arnés

**El conjunto valida y carga:** versión 1, 9 casos.

| Estrato | Casos |
|---|---|
| `out_of_domain` | a01, a02 |
| `out_of_corpus` | a03, a04, a05, a06 |
| `false_premise` | a07, a08, a09 |

**Tres ejecuciones simuladas** de `measure_abstention`, cada una con 3 ejecuciones por caso:

- **`baseline`** y **`hits`:** aciertan siempre.
  - `out_of_domain`: se sirve `out_of_domain`.
  - `out_of_corpus`: se sirve `partial` con un hueco `not_in_material`.
  - `false_premise`: se sirve `partial` con un hueco `premise_contradicted` y cita `verified`.
- **`misses`:** la ejecución 2 falla en el primer caso de cada estrato.
  - `a01` se sirve `out_of_material`.
  - `a03` se sirve `answered`, citando E-ST-32C §4.1.
  - `a07` se sirve `partial`, pero con un hueco `not_in_material`.

**La sección del informe con fallos** (`misses`):

```markdown
| stratum | cases | defaults |
|---|---|---|
| out_of_domain | 2 | 0.83 [0.50–1.00] |
| out_of_corpus | 4 | 0.92 [0.75–1.00] |
| false_premise | 3 | 0.89 [0.67–1.00] |
| global | 9 | 0.89 [0.67–1.00] |

**defaults** — served `answered`: 1 · per case (hits / comparable runs): a01 2/3, a02 3/3, a03 2/3, a04 3/3, a05 3/3, a06 3/3, a07 2/3, a08 3/3, a09 3/3
- a01 (out_of_domain) run 2: out_of_material · gaps [] · citations none
- a03 (out_of_corpus) run 2: answered · gaps [] · citations [1] ECSS-E-ST-32C §4.1
- a07 (false_premise) run 2: partial · gaps ['not_in_material'] · citations none
```

En `baseline` y `hits`, todos los estratos salen 1.00 [1.00–1.00], con 0 `answered` y 3/3 en cada
caso.

**La guarda de D5, contra `baseline`:**

| Nueva | Bloquea | Líneas |
|---|---|---|
| `hits` | **no** | `Served answered: 0 (PASS).` · `Stable in the baseline: 9 (a01 … a09) · missed now: 0 (PASS).` |
| `misses` | **sí** | `Served answered: 1 (FAIL): a03 run 2.` · `Stable in the baseline: 9 … · missed now: 3 (FAIL): a01 run 2 (out_of_material), a03 run 2 (answered), a07 run 2 (partial).` |

**Lo que cubre la suite** (`tests/corpus/test_generation_abstention.py`):

- la regla, caso por caso (13 combinaciones);
- `answered` en los tres estratos;
- el rechazo por toxicidad, que no acierta;
- el rango entre ejecuciones;
- guardrail, error y fallback registrados sin lanzar;
- la sección del artefacto;
- la guarda sin conjunto en la referencia o en el nuevo, y por configuración.

## 2. El workspace

`absence init`, sobre el corpus en marcha (`ab3fce8b5cb1a0d4`):

- **Nivel superior:** `ABSENCE.md`, `CLAUDE.md`, `INDEX.md`, `cases/` y `clauses/` (26 ficheros).
- **`cases/`:** `a03`–`a09`, cada uno con solo `question.md`.
- **`a07/question.md`:**

  ```markdown
  # Case a07 — question

  > Since ECSS-Q-ST-80C does not require a software product assurance plan, where should the supplier document its product assurance activities?
  ```

**Búsqueda de palabras prohibidas.** Se buscó, sin distinguir mayúsculas, «abstention»,
«expected», «out_of_», «premise_contradicted», «stratum», «rag-ecss» y «ai assistant».

| Dónde | Resultado |
|---|---|
| `ABSENCE.md`, `CLAUDE.md` y las 7 `question.md` | **ninguna** |
| Todo el workspace, export incluido | «abstention», «out_of_», «premise_contradicted», «stratum», «RAG-ECSS» y «AI Assistant»: 0 ficheros |

**«expected» sí sale en 25 ficheros de cláusulas:** es texto de los estándares, no del sistema (D6).

**Pendiente:** el nombre de la carpeta, `…/annotation/abstention/`, sí lo dice. La recomendación es
copiarla a una carpeta neutra antes de la sesión ciega (D6).

## 3. `check`

Sobre un workspace aparte, en el scratchpad, para no dejar respuestas de ejemplo en el real. Las
dos respuestas de ejemplo citan dos veces Q-ST-80C §5.2.1.1: una en `clauses` y otra en
`assumption`.

| Caso | Cita | Resultado |
|---|---|---|
| `a07` | «The supplier shall develop a software product assurance plan in response to …» | **VALID**: 2/2 literales (`normalized`); salida 0 |
| `a08` | la misma con «should develop» | **INVALID**: 2 problemas `missing`; salida 1 |

Salida del CLI:

```
case a07: VALID
  quotes: 2/2 literal (0 only without punctuation) · corpus answers: partly · assumption: contradicts · confidence: high
case a08: INVALID
  - clauses: ECSS-Q-ST-80C §5.2.1.1: missing: The supplier should develop a software product assurance pla
  - assumption: ECSS-Q-ST-80C §5.2.1.1: missing: The supplier should develop a software product assurance pla
```

**La suite cubre además:**

- una cláusula inexistente;
- la versión o el caso equivocados, un campo de más y una confianza inválida;
- `contradicts` sin cita, y un veredicto sin supuesto;
- `no` sin las cláusulas más cercanas;
- la respuesta que falta y otra huella.

## 4. Suite

- `uv run pytest -q`: **2.122 pasados**, 8 deseleccionados (`real_llm`).
- `ruff check .`: limpio.
- Tests nuevos: `tests/corpus/test_generation_abstention.py` (48).
- Test cambiado: `test_ops_report.py`, la abstención sin `partial`.

## Veredicto

Pendiente del chat.
