# S15 — UAT del brief 4: deadline de extremo a extremo

## Cómo se ejecutó

- **Stack:** `-p s15check` en forma de producción, con imágenes del árbol del brief.
  - El stack de Salva se paró con `docker stop` y se volvió a arrancar con `docker start`.
  - Al final, `down -v` de `s15check`, que es mío.
- **Deadline de 5 s:** un override fuera del repo que pone `REQUEST_DEADLINE_SECONDS: "5"` en `api`
  y en `frontend`. Con la variable de la shell no basta, porque la API lee el `.env` por
  `env_file`.
- **Coste:** ≈ 0,004 USD.
- **Evidencia:** `data/groundtruth/generation/runs/uat_s15_4_20261124.json`.
- **Captura:** `data/groundtruth/uat/screens/s15/brief-4/front_504_light_1440.png`.
- **Registros:** `S15-4-*` en `records.jsonl`, `pending`.

## 1. Puerta de D3

| Fuente | Intentos | Mediana | p95 | p99 | Máximo |
|---|---|---|---|---|---|
| 5 ejecuciones del arnés con `llm_attempts` (23-10 a 21-11), Haiku 5.5 | **603** | 16,5 s | 28,3 s | **36,6 s** | 47,0 s |

**Pasa:** n ≥ 30 y p99 < 50 s. Desglose por ejecución en `S15-decisions-4.md` §1.

## 2. Mockeado (suite de contrato)

| Caso | Test | Resultado |
|---|---|---|
| LLM más lento que el deadline → corte en deadline + ε, con `query_stages` bien formado | `test_deadline.py::test_a_model_slower_than_the_deadline_is_cut_and_its_attempt_cancelled` | `DeadlineExceeded` entre 0,3 y 0,8 s con un deadline de 0,3 s; `outcome = DeadlineExceeded`, intentos `["cancelled"]`, etapa `llm` presente y `compose` ausente; `llm_call_failed` con `cancelled` y `cost_usd = None` |
| … por HTTP | `test_the_router_answers_504_with_the_reference` | 504, `detail` empieza por `deadline_exceeded` y vuelve el `X-Request-ID` enviado |
| El deadline cubre el retrieval | `test_the_deadline_covers_retrieval` | `DeadlineExceeded` sin intentos |
| Los guardrails quedan fuera | `test_the_guardrails_are_outside_the_deadline` | Moderación de 0,5 s con un deadline de 0,3 s: respuesta servida |
| Timeout de intento → fallback sin reintentar el primario | `test_llm_wrapper.py::test_a_timed_out_primary_goes_to_the_fallback_without_a_retry` | Llamadas `["anthropic", "openai"]`. Con la política vieja, `anthropic` ×3: el test discrimina |
| Configuración del Router | `test_the_router_bounds_each_attempt_and_never_retries_a_timeout` | `timeout = 60`, timeout 0, rate limit 2, 5xx 1 |
| Reintento por esquema que no cabe → se salta y se registra | `test_a_schema_retry_that_cannot_fit_is_skipped_and_logged` | 1 llamada, `InvalidStructuredOutput` y `schema_retry_skipped_no_budget` |
| … y el que cabe sigue | `test_a_schema_retry_that_fits_still_runs` | 2 llamadas, `schema_attempts = 2` |
| El front muestra el 504 con referencia | `test_errors.py::test_a_504_says_the_answer_took_too_long_with_the_reference` | Mensaje del brief y `Reference: \`aabbccdd\`` |
| Timeout del front derivado | `test_config.py` (2 tests) | 5 → 20 s y 120 → 135 s |

**Suite:** 1.989 pasados. **`ruff check .`:** limpio. **`compose config -q`:** las dos formas.

## 3. Real: deadline de 5 s (`S15-4-deadline-cut`, `S15-4-front-504`)

Pregunta, desde el front: «How should software requirements be traced to the system requirements?»,
que no está en el catálogo.

| Qué | Resultado |
|---|---|
| Front | «The answer took too long to prepare. Please try again; a shorter or more specific question may help.» y `Reference: ad36cfe8`, a los 7,8 s |
| Log del front | `backend_request_failed status=504 reference=ad36cfe8` |
| `query_stages` | `outcome: DeadlineExceeded`, `total_ms: 6631`: guardrails 1.627 ms + **5.004 ms** de deadline. Etapas `embedding` 1.770, `db` 122, `expansion` 14, `xref` 176, `doc_pointers` 16, `prompt` 0,5 y `llm` 2.906 |
| Intento | `llm_attempts: [{attempt 1, 2905.6 ms, outcome: cancelled}]` |
| Cancelación | `llm_call_failed`: `CancelledError`, `cancelled: true`, `cost_usd: null`. Sin `llm_call_completed` |
| Búsqueda (runbook §12/§14) | `logs api \| Select-String ad36cfe8 \| Select-String "llm_call\|query_stages"` encuentra las tres líneas |

**Captura:** `front_504_light_1440.png`. Es el mensaje en rojo con la referencia en monoespaciada,
en su propia línea, como en el brief 3.

**El servidor cortó primero:** el front tenía 5 + 15 = 20 s de timeout, y el error le llegó a los
7,8 s como 504, no como «did not answer in time».

## 4. Real: deadline por defecto (`S15-4-smoke-default`)

Stack recreado sin el override: `REQUEST_DEADLINE_SECONDS = 120` en `api` y `frontend`.

```
PASS  GET /health/live - HTTP 200
PASS  GET /health/ready - HTTP 200
PASS  question outside the catalog - 11 examples offered
PASS  POST /api/v1/query - HTTP 200, reference 83c10cf7
PASS  served live - served_from=live
PASS  model was called - cost_usd=0.00196572
PASS  status in the enum - status=answered
PASS  a verified quote - 5 verified of 5 quotes
PASS  no error degradation - none
SMOKE PASSED
```

`query_stages`: `served` en 16,4 s, con un intento `valid` de 14,3 s.

## 5. Clave del catálogo

`validity_key(system_identity("ab3fce8b5cb1a0d4"))` = `cc22cc5ed0afcc6c`, antes y después, igual a la
de las entradas de `catalog.json`. Las variables nuevas no entran en la clave.

## Veredicto

Juicio del chat, 2026-11-24. **Brief 4 aceptado: 4/4 ok.**

| Comprobación | Veredicto | Razón |
|---|---|---|
| 1. Puerta de D3 | ok | n = 603 y p99 de 36,6 s: los 60 s tienen margen. El hueco del fallback sin medir queda anotado; hereda el tope y no hay base para otro valor |
| 2. Mockeado | ok | Cubre el corte, el 504 con referencia, el retrieval dentro del deadline, los guardrails fuera, el paso al fallback sin reintento y el reintento por esquema que no cabe. Los tests discriminan: se comprobó que con la política vieja fallan |
| 3. Deadline de 5 s | ok | El servidor cortó primero (504 a los 7,8 s frente a un timeout de cliente de 20 s), el intento quedó cancelado sin `llm_call_completed` y la traza se encuentra por la referencia. Render coherente con el brief 3 |
| 4. Smoke por defecto | ok | El camino normal no cambia, y la clave del catálogo tampoco (`cc22cc5ed0afcc6c`) |

**Contexto que cambia la lectura:** el timeout efectivo era de 6.000 s por llamada en el Router y de
600 s en los SDK. El gasto huérfano no era teórico.

**Remate para el brief 5, menor:** los guardrails quedan fuera del deadline (decisión del brief),
pero el margen del cliente (+15 s) no los cubre. En el peor caso, la moderación (3 × 10 s) más el
deadline completo (120 s) suman 150 s, por encima de los 135 s del front. El cliente debe esperar
deadline + cota de los guardrails + margen.
