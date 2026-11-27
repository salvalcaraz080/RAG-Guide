# S16 — UAT del brief 3: informe operativo y tope diario de coste

## Cómo se ejecutó

- **Stack:** `-p s16check`, el mismo volumen del brief 2, con las filas reales de esa UAT. El
  brief 1 no dejó filas: es anterior a `request_log`.
- **Override** fuera del repo: base en 5433, API en 8001 y front en 8502. Un segundo override pone
  `DAILY_COST_LIMIT_USD=0.000001` solo en la API.
- **`init`** aplicó `0008` y los permisos: `request_log` solo `INSERT` y `request_log_cost_today`
  solo `SELECT`.
- **Al final,** `down` sin `-v`; tu stack no se tocó.
- **Script:** `uv run --with playwright python -m scripts.s16_uat_3 evidence`, y `records`.
- **Coste: 0.** Ninguna petición llegó al modelo.
- **Evidencia:** `data/groundtruth/generation/runs/uat_s16_3_20261125.json`.
- **Captura:** `data/groundtruth/uat/screens/s16/brief-3/budget_exhausted_light_1440.png`.
- **Registros:** los 4 `S16-3-*` en `records.jsonl`, `pending`.

## 1. Informe

**Filas del periodo:**

- **Reales del brief 2:** una en vivo, una del catálogo y dos 503 de retrieval.
- **Sembradas, una por aviso que las reales no disparan:**
  - un fallback;
  - una respuesta con una cita `misattributed`, un ref retirado, `needs_review` y reintento por
    esquema;
  - una de 1,20 USD hoy, por encima del 50 % de 2,00;
  - una de otra identidad (`prev0identity000`) hace 3 días;
  - una valoración «Poor» nueva en `feedback`.

La fila sembrada a 89 días en el brief 2 queda fuera de los 7 días.

**Comprobaciones:**

| Comprobación | Resultado |
|---|---|
| Los seis avisos de D3 salen, al principio | sí: fallback, 2 × 503, alucinación, coste > 50 %, cambio de identidad, 1 «Poor» |
| Un bloque por identidad | sí: `prev0identity000` y `cc22cc5ed0afcc6c` |
| Cada percentil con su N y marcado con N < 20 | sí: p50, p95 y la mediana de coste, con N = 1 y N = 4 |
| Escrito en `data/ops/` | `data/ops/ops_report_20261125T173535Z.md` |
| Desde PowerShell 5.1, como en el RUNBOOK §17 | sí (`--since 24h`) |

**El informe completo:**

````markdown
# Operational report

2026-11-18 17:35 → 2026-11-25 17:35 UTC · 8 requests · today 1.2101 / 2.00 USD

## Alerts

- ⚠️ Fallback answered 1 live answer(s).
- ⚠️ 2 server error(s): 503 × 2.
- ⚠️ Hallucination KPIs above zero: `unverified_quotes` 1, `invalid_ref` 1, `needs_review` 1, `schema_retries` 1.
- ⚠️ Today's cost is 1.2101 USD, above 50 % of the daily limit (2.00 USD).
- ⚠️ The output identity changed within the period: 2 identities (one block each below).
- ⚠️ 1 new «Poor» rating(s) to review (`scripts/feedback.py list`).

## Identity `prev0identity000`

2026-11-22 17:35 → 2026-11-22 17:35 UTC

### Volume

- Live answers: 1
- Catalog answers: 0
- Errors: 0
- Evaluation mode (left out below): 0

### Statuses (live answers)

- `answered`: 0 / 1 (0.0 %)
- `partial`: 0 / 1 (0.0 %)
- `out_of_domain`: 0 / 1 (0.0 %)
- `out_of_material`: 1 / 1 (100.0 %)
- Abstention (`out_of_domain`, `out_of_material`, `partial`): 1 / 1 (100.0 %)

### Gaps and degradations (live answers)

- Gaps by kind: none
- Degradations: none

### Hallucination before the guardrail (live answers)

- Quotes not `verified`: 0 (misattributed 0, modal edit 0, not found 0)
- Refs retired (`invalid_ref`): 0
- Statements without a source: 0
- Quotes reassigned to another clause: 0
- Answers flagged `needs_review`: 0 / 1 (0.0 %)
- Answers that needed a schema retry: 0 / 1 (0.0 %)

### Fallback and errors

- Fallback: 0 / 1 (0.0 %) live answers
- Errors by type: none

### Cost

- Total: 0.0020 USD (evaluation mode included)
  - 2026-11-22: 0.0020 USD
- Per live answer, median: 0.0020 USD (N = 1) — **not significant (N < 20)**

### Latency (live answers)

- p50: 15.0 s (N = 1) — **not significant (N < 20)**
- p95: 15.0 s (N = 1) — **not significant (N < 20)**

## Identity `cc22cc5ed0afcc6c`

2026-11-25 15:35 → 2026-11-25 17:05 UTC

### Volume

- Live answers: 4
- Catalog answers: 1
- Errors: 2
- Evaluation mode (left out below): 0

### Statuses (live answers)

- `answered`: 2 / 4 (50.0 %)
- `partial`: 2 / 4 (50.0 %)
- `out_of_domain`: 0 / 4 (0.0 %)
- `out_of_material`: 0 / 4 (0.0 %)
- Abstention (`out_of_domain`, `out_of_material`, `partial`): 2 / 4 (50.0 %)

### Gaps and degradations (live answers)

- Gaps by kind: `not_in_material`: 1
- Degradations: `expansion_truncated`: 1

### Hallucination before the guardrail (live answers)

- Quotes not `verified`: 1 (misattributed 1, modal edit 0, not found 0)
- Refs retired (`invalid_ref`): 1
- Statements without a source: 0
- Quotes reassigned to another clause: 0
- Answers flagged `needs_review`: 1 / 4 (25.0 %)
- Answers that needed a schema retry: 1 / 4 (25.0 %)

### Fallback and errors

- Fallback: 1 / 4 (25.0 %) live answers
- Errors by type: `ContextUnavailable (503)`: 2

### Cost

- Total: 1.2101 USD (evaluation mode included)
  - 2026-11-25: 1.2101 USD
- Per live answer, median: 0.0040 USD (N = 4) — **not significant (N < 20)**

### Latency (live answers)

- p50: 19.0 s (N = 4) — **not significant (N < 20)**
- p95: 25.0 s (N = 4) — **not significant (N < 20)**
````

## 2. Tope

Con `DAILY_COST_LIMIT_USD=0.000001` (`printenv` en la API) y un gasto de hoy de 1,2101 USD según la
vista:

| Petición | Resultado |
|---|---|
| Pregunta en vivo | **503**, `budget_exhausted: the service has reached its usage limit for today; try again tomorrow` |
| Sus eventos | `budget_exhausted` (`spent_usd` 1,210136, `limit_usd` 1e-06) y `request_log_written`. **Ningún `llm_call_started`**, ni guardrails ni retrieval |
| Su fila | `outcome = BudgetExhausted`, 503, `served_from = live`, sin coste ni respuesta |
| Pregunta del catálogo | **200**, `served_from = catalog` |
| Desde el front | «The service has reached its usage limit for today. Please try again tomorrow.», `Reference: fd969f03`, en 1,5 s |

![Tope agotado en el front, claro, 1440 px](../../../RAG-ECSS/data/groundtruth/uat/screens/s16/brief-3/budget_exhausted_light_1440.png)

## 3. Suma rota

Con el `SELECT` de la vista revocado a la API (y el del corpus también, para que la petición
pare en el retrieval sin coste):

- **Eventos:** `cost_cap_unchecked` → `retrieval_failed` → `query_stages` → `request_log_written`.
- **`cost_cap_unchecked`:** `ProgrammingError`, «permission denied for view
  request_log_cost_today», `limit_usd` 1e-06. Lleva el error del driver, sin la sentencia.
- **La petición siguió:** pasó el tope aunque el límite era 0,000001, y acabó en 503 de retrieval.
  `llm_call_started` no aparece porque el retrieval ya había fallado.

## 4. Privilegio

Con la credencial de la API, `rag_ecss_app`:

| Consulta | Resultado |
|---|---|
| `SELECT question FROM request_log` | `permission denied for table request_log` |
| `SELECT response FROM request_log` | `permission denied for table request_log` |
| `SELECT cost_usd FROM request_log` | `permission denied for table request_log` |
| `SELECT cost_usd FROM request_log_cost_today` | `1.21013625` |

## 5. Suite

`uv run pytest -q`: **2.074 pasados**, 8 deseleccionados (`real_llm`). `ruff check .`: limpio.

Tests nuevos:
- `tests/app/test_cost_cap.py` (9):
  - por debajo y en el tope;
  - sin proveedor ni contexto;
  - la fila del rechazo, y el catálogo servido;
  - lectura fallida o colgada;
  - coste de un 502 por salidas inválidas, y fallo de proveedor sin coste;
  - la API solo lee la vista.
- `tests/app/test_ops_report.py` (28): periodos, percentil, cada aviso por separado, evaluación
  sin avisos, bloques por identidad, abstención, N marcado y coste por día.
- `tests/frontend/test_errors.py`: el mensaje de `budget_exhausted`.

## Veredicto

Pendiente del chat. Para juzgar:

- el texto del mensaje del front;
- los valores sugeridos para las consolas (RUNBOOK §18).
