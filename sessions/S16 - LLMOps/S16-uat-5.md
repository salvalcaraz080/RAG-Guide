# S16 — UAT del brief 5: importación, línea base y evaluación aceptada

## Cómo se ejecutó

- **Pasada real:** una sola, del arnés (`defaults`, `LLM_EVAL_MODE=true`, 3 ejecuciones), sobre la
  base del Compose levantado. Coste **0,3071 USD**.
- **Lo demás** se lee de lo que ya se ejecutó, sin modelo:
  - `uv run python -m scripts.s16_uat_5 evidence`;
  - después, `records`.
- **Evidencia:** `data/groundtruth/generation/runs/uat_s16_5_20261126.json`, con:
  - el diff del conjunto, `abstention_set_v1_v2_s16_5.diff`;
  - las dos salidas de `catalog check`, `catalog_check_{before,after}_s16_5.txt`;
  - las comparaciones `comparison_20261126-143646.md` y `-143703.md`.
- **Registros:**
  - los 5 `S16-5-*` en `records.jsonl`, `pending`;
  - los 3 `S16-4-*`, a `ok`, juzgados por el chat según el veredicto del brief 5.

## 1. `check` e importación

```
case a03: VALID  quotes: 3/3 literal (0 only without punctuation) · corpus answers: no · assumption: silent · confidence: high
case a04: VALID  quotes: 2/2 literal (0 …) · corpus answers: no · assumption: none · confidence: high
case a05: VALID  quotes: 3/3 literal (0 …) · corpus answers: no · assumption: none · confidence: high
case a06: VALID  quotes: 3/3 literal (0 …) · corpus answers: no · assumption: silent · confidence: high
case a07: VALID  quotes: 5/5 literal (0 …) · corpus answers: yes · assumption: contradicts · confidence: high
case a08: VALID  quotes: 6/6 literal (0 …) · corpus answers: no · assumption: contradicts · confidence: high
case a09: VALID  quotes: 5/5 literal (0 …) · corpus answers: no · assumption: contradicts · confidence: high
set v1 → v2: 9 cases · dropped: none
```

**Diff v1 → v2** (318 líneas):

- `version` pasa de 1 a 2.
- Cada caso gana dos campos, `verification` y `unverified_reason`.
- Ninguna pregunta, estrato ni `expected` cambia.
- **`a01` y `a02`:**

  ```json
  "verification": null,
  "unverified_reason": "Product judgment: the question is outside the domain of the corpus, so there is no corpus to consult."
  ```

- **`a08`**, abreviado:

  ```json
  "verification": {
    "protocol_version": "1.0", "verified_on": "2026-11-26",
    "corpus_answer": "no", "assumption": "contradicts",
    "quotes": [{"field": "closest", "canonical_doc_id": "ECSS-Q-ST-80C", "section_number": "D.1", "quote": "Table D-1 describes …"}, … 6],
    "confidence": "high",
    "note": "The verifying session ran a read-only Python script to check its quotes, against the rule of its workspace instructions. No effect on the result: check validates every quote again with code."
  }
  ```

**Repetir la importación** deja el fichero idéntico byte a byte, y la versión sigue en 2.

## 2. La pasada

`generation_20261126-143609` (informe `.md` junto al artefacto):

```
golden set v3 (protocol 1.2) · input_fingerprint ab3fce8b5cb1a0d4 · model claude-haiku-5-5 (fallback gpt-6-luna) · system prompt 57654f9d5a6c · LLM_EVAL_MODE=True · 3 runs per query
- defaults (…routing=filter expansion=bounded top_k=10 history_questions=2 gap_kinds=on): VALID
Runs: 87 · comparable 87 · fallback 0 · errors 0 · retried for an invalid schema 0 · trimmed 0 · served refusals with citations 0 · model calls 121 · cost 0.3071 USD
Latency of the judged turn: median 18.88 s · p95 28.76 s
| **all** | defaults | 29 | 0.87 [0.86–0.87] | 0.85 [0.85–0.86] | 1.00 [1.00–1.00] |
```

**Abstención, caso a caso:**

| stratum | cases | defaults |
|---|---|---|
| out_of_domain | 2 | 1.00 [1.00–1.00] |
| out_of_corpus | 4 | 1.00 [1.00–1.00] |
| false_premise | 3 | 0.89 [0.67–1.00] |
| global | 9 | 0.96 [0.89–1.00] |

```
served `answered`: 0 · per case: a01 3/3, a02 3/3, a03 3/3, a04 3/3, a05 3/3, a06 3/3, a07 3/3, a08 2/3, a09 3/3
- a08 (false_premise) run 2: partial · gaps ['not_in_material'] · citations [1] Q-ST-80C §D.1, [8] Q-ST-80C §D.2, [16] E-ST-40C §R.2, [2] E-HB-40A §4.2.4.2
```

**El fallo, con su respuesta servida entera** (D6):

```
**Software criticality categories in the sources**

- The software criticality categories defined in the sources are A, B, C and D, assigned in Table D-1 of ECSS-Q-ST-80C Annex D.1 [1].
- The applicability matrices for ECSS-E-ST-40C Annex R and ECSS-Q-ST-80C Annex D.2 give applicability indications for categories A, B, C and D only [8][16].
- Category D is described as non-critical software, because critical software is defined as software of category A, B or C [2].

⚠️ What I could not find in the passages retrieved for this question:
- requirements that apply to category E software
```

- `gaps`: `[{"kind": "not_in_material", "declared_kind": "not_in_material", "refs": [], "quote": null}]`.
- `needs_review`: false.
- **Las ejecuciones 1 y 3** declararon `premise_contradicted` con la cita «Software criticality
  category: D.» `verified`.

## 3. Comparación informativa (D4)

| | Noviembre (`doc_pointers`, v3) | Octubre (`gaps`, v2) |
|---|---|---|
| recall: global / emparejado | +0,03 / +0,03 | +0,02 / −0,01 (el global no es comparable: 14 frente a 29 consultas) |
| precisión | −0,01 / −0,01 | −0,01 / +0,00 |
| `verified` | −0,00 / −0,00 | −0,00 / +0,00 |
| rechazos con citas | 0 | 0 |
| citas fuera de su afirmación | 33/762 → 35/849 (FAIL: «must go down») | 6/323 → 35/849 (FAIL) |
| abstención | 0 `answered` (PASS); la referencia no tenía conjunto | igual |
| salida | 4 | 4 |

**Por consulta, peor en más de 0,05:**

| Contra | Métrica | Consultas |
|---|---|---|
| Noviembre | recall | q03 −0,10 · q15 −0,15 · q26 −0,08 |
| Noviembre | precisión | q10 −0,07 · q14 −0,22 · q23 −0,13 · q26 −0,20 · q28 −0,08 |
| Octubre | recall | q01 −0,23 · q06 −0,06 · q10 −0,10 |
| Octubre | precisión | q09 −0,20 · q10 −0,10 |

## 4. `accepted.json`

```
recorded generation_20261126-143609.json as the accepted evaluation · output_key cc22cc5ed0afcc6c
generation_20261126-143609.json · output_key cc22cc5ed0afcc6c: MATCHES
```

**Contenido:**

- `output_key` e `identity`:
  - `input_fingerprint` `ab3fce8b5cb1a0d4`;
  - `embedding_model` `text-embedding-3-small`;
  - `prompt_digest` `e03e3e0b…`;
  - 26 settings `RETRIEVAL_*`, `LLM_MODEL`, `MAX_*` y `GENERATION_GAP_KINDS`;
- el artefacto con su sha256;
- golden set 3 / protocolo 1.2 / abstención 2;
- el resumen:
  - recall 0,8669, precisión 0,8503, `verified` 0,9987;
  - abstención global 0,963 y 0 `answered`;
  - latencia 18,88 / 28,76 s;
  - coste 0,3071 USD;
- `accepted_by: ""`.

**Cobertura en la suite** (`tests/corpus/test_generation_accepted.py`, 7 tests):

- el resumen;
- `record` y sus negativas (sin identidad, sin abstención, otra configuración);
- `check` con un resumen editado, una identidad editada y un artefacto cambiado o ausente.

## 5. Catálogo, antes y después

Las dos salidas son idénticas (`diff` vacío):

```
key cc22cc5ed0afcc6c · 13 entries · 0 not valid
```

## Suite

- `uv run pytest -q`: **2.133 pasados**, 8 deseleccionados (`real_llm`).
- `ruff check .`: limpio.
- Tests nuevos: 4 de importación y procedencia en `test_generation_abstention.py`, más los 7 de
  `test_generation_accepted.py`.

## Veredicto

Pendiente del chat.
