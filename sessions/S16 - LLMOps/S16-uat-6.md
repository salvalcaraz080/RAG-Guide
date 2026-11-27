# S16 — UAT del brief 6: puerta de evaluación por evidencia

## Cómo se ejecutó

- **Clon limpio** del repo, en el scratchpad de la sesión:
  - rama `s16-llmops` con el diff del brief aplicado, sin `.env` ni `data/`;
  - ninguna variable `RETRIEVAL_*` ni `LLM_MODEL` en el entorno;
  - `ANTHROPIC_API_KEY=sk-ci-not-a-key`, como el job de CI;
  - ramas temporales locales para los rojos, borradas al terminar.
- **Stack `-p s16check`:**
  - el volumen propio de los briefs 2 y 3, y un override fuera del repo (base en 5433, API en 8001);
  - la imagen construida del árbol del brief;
  - al final, `down` sin `-v`. Tu stack no se tocó.
- **Coste: 0.** Ninguna llamada al modelo.
- **Script:** `uv run python -m scripts.s16_uat_6 evidence`, y después `records`.
- **Evidencia:** `data/groundtruth/generation/runs/uat_s16_6_20261127.json`, a partir de
  `uat_s16_6_{ci,red,startup,ops,compare}.txt` y las comparaciones `comparison_20261127-102442.md`
  y `-102448.md`.
- **Registros:** los 6 `S16-6-*` en `records.jsonl`, `pending`; los 5 `S16-5-*`, a `ok` (juez: el
  chat, por su veredicto en el brief 6).

**`accepted_by`:** vacío durante la UAT (ver `S16-decisions-6.md`, D2), así que las salidas de los
puntos 1 y 2 llevan además la línea de `accepted_by`. Salva lo rellenó después y `gate` sale en verde
(punto 1).

## 1. `gate` sobre `s16-llmops` (los comandos del job `test`)

```
## ruff
All checks passed!
exit 0
## pytest -rs
SKIPPED [1] tests\corpus\test_uat_records.py:151: the stored responses live in data/, not versioned
========== 2143 passed, 1 skipped, 8 deselected, 1 warning in 54.84s ==========
exit 0
## gate
output_key cc22cc5ed0afcc6c · accepted by (nobody): CLOSED
  - accepted_by is empty: the evaluation is recorded, not accepted
To open the gate: once the chat accepts generation_20261126-143609.json in writing in its verdict, fill
accepted_by in accepted.json.
exit 1
```

- **La identidad que rehace el código coincide con la aceptada:** ningún `component changed`.
- **El único rojo es `accepted_by`.**
- **Verde tras rellenar `accepted_by`** (Salva), en el repo:

  ```
  output_key cc22cc5ed0afcc6c · accepted by chat: S16 brief 5 verdict, 2026-11-26: OPEN
  exit 0
  ```

## 2. Rojo por componente, cada uno en su rama temporal

| Cambio | Salida | Componentes |
|---|---|---|
| Una palabra en `app/prompts/query/system.md` | 1 | `component changed: prompt_digest` |
| Una palabra en `app/prompts/query/gap_kinds.md` | 1 | `component changed: prompt_digest` |
| `RETRIEVAL_TOP_K` por defecto, de 10 a 12 | 1 | `component changed: settings.RETRIEVAL_TOP_K` |
| `LLM_MODEL` por defecto, a `claude-sonnet-5-5` | 1 | `component changed: settings.LLM_MODEL` |

- **Cada rama nombra exactamente su componente,** más la línea de `accepted_by` (límite de arriba).
- **La regla de huecos** (`gap_kinds.md`) también es prompt, porque `GENERATION_GAP_KINDS` está
  `on` por defecto.
- **Las ramas se borraron;** al terminar solo quedaban `s16-llmops` y la base de la UAT.

## 3. `accepted_by` vacío

Rojo: es el estado actual (punto 1). La suite lo cubre también con un valor de solo espacios.

## 4. El paso de CI en local

Los mismos tres comandos del workflow (`ruff check .`, `pytest -rs`, `accepted.py gate`), con
`--no-sync` tras `uv sync --frozen` y la clave falsa, en el clon limpio. Salida en el punto 1. El
remoto se prueba en diciembre.

## 5. Arranque y `ops_report` en `-p s16check`

**Arranque sin la variable:**

```
{"key": "cc22cc5ed0afcc6c", "event": "output_identity_accepted", "level": "info", …}
{"entries": 13, "stale": 0, "offered": 11, "key": "cc22cc5ed0afcc6c", "event": "catalog_loaded", …}
```

**Con `RETRIEVAL_TOP_K=12`** (en un segundo override, solo en la API; `printenv` → `12`):

```
{"components": ["settings.RETRIEVAL_TOP_K"], "accepted_key": "cc22cc5ed0afcc6c", "system_key": "92524bb7439b4bd2", "event": "output_identity_not_accepted", "level": "warning", …}
… 13 × catalog_entry_stale …
{"entries": 13, "stale": 13, "offered": 11, "key": "92524bb7439b4bd2", "event": "catalog_loaded", …}
```

`/health/ready` → **200**: el arranque no se bloquea.

**`ops_report --since 1h`**, con dos filas sembradas como propietario: una con la clave aceptada y
otra con `b6seeded00000000`.

```
## Alerts

- ⚠️ The output identity changed within the period: 2 identities (one block each below).
- ⚠️ 1 request(s) under an output identity that is not the accepted evaluation's (`cc22cc5ed0afcc6c`): `b6seeded00000000` × 1 (`corpus/RUNBOOK.md` §14).
```

- **Con solo la clave aceptada no hay aviso.** Lo cubre la suite: `alerts([...k1], accepted_key="k1")
  == []`.
- **Una fila sin clave tampoco avisa.**

## 6. D5: las dos comparaciones del brief 5 con el criterio por tasa

Las dos con `--baseline-config` y `--new-config defaults`, como en el brief 5:

```
## generation_20261102-111935.json · doc_pointers
Quotes outside their statement: 33 of 762 (4.3%) → 35 of 849 (4.1%) (PASS: the rate may rise 1% at most).
Served `answered`: 0 (PASS).
exit 0
## generation_20261024-140241.json · gaps
Quotes outside their statement: 6 of 323 (1.9%) → 35 of 849 (4.1%) (FAIL: the rate may rise 1% at most).
Served `answered`: 0 (PASS).
exit 4
```

- **Noviembre** queda limpio: era su único rojo.
- **Octubre** sube 2,2 puntos y sale en rojo. La tasa agrupada no se empareja por consulta: son 14
  consultas de la v2 frente a 29 de la v3.

Solo se informa; no se ha cambiado nada más.

## Suite

- `uv run pytest -q`: **2.144 pasados**, 8 deseleccionados (`real_llm`).
- `ruff check .`: limpio.
- `accepted.py check`: MATCHES.
- `catalog check`: clave `cc22cc5ed0afcc6c`, 13 entradas, 0 no válidas.
- `records check`: 147 válidos.

**Tests nuevos:**

- `test_generation_accepted.py::TestGate` (6):
  - la identidad sin entorno;
  - la puerta abierta;
  - cada componente nombrado;
  - `accepted_by` vacío;
  - la clave incoherente;
  - la salida de la CLI.
- `test_catalog.py` (4): las diferencias por componente, el aviso de arranque, sin registro, y que
  `load_catalog` llame a la comprobación.
- `test_ops_report.py` (1): el aviso nuevo.
- `test_generation_harness.py`: el criterio por tasa, sustituido.

## Veredicto

**ok** en las 6 comprobaciones (chat, en el brief 7). La comparación con octubre en rojo es solo
informativa y no pide acción. Registros `S16-6-*` a `ok`.
