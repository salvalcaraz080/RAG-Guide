# S15 — UAT del brief 3: operabilidad

## Cómo se ejecutó

- **Stack:** `-p s15check` en forma de producción (`-f docker-compose.yml`), con imágenes
  construidas desde el árbol del brief. El stack de Salva se paró con `docker stop`, porque ocupa
  los mismos puertos, y se volvió a arrancar con `docker start` al final. Sus datos no se tocaron.
- **Al terminar:** `down -v` de `s15check` y de `s15port`, que son proyectos míos con volúmenes
  propios.
- **Front:** Playwright, tema claro, 1440 px, con la pregunta «How should software requirements be
  traced to the system requirements?», que no está en el catálogo. Se lanzó con
  `uv run --with playwright python -m scripts.s15_uat_3 capture <caso>`.
- **Comandos del runbook:** en PowerShell 5.1, tal como están escritos, con `-p s15check` añadido.
- **Coste:** ≈ 0,0023 USD, el smoke.
- **Evidencia:** `data/groundtruth/generation/runs/uat_s15_3_20261124.json`.
- **Capturas:** `data/groundtruth/uat/screens/s15/brief-3/` (no commiteadas).
- **Registros:** `S15-3-*` en `records.jsonl`, `pending`.

## 1. Runbook: cada comando

| § | Comando | Ejecutado | Salida resumida |
|---|---|---|---|
| 0 | `compose config -q` | sí | sin salida, exit 0 |
| 0 | `Test-Path data/processed/embeddings.json` | sí | `True` |
| 0 | `docker info --format …` | sí | `29.4.3` |
| 0 | `up -d --build --wait` (producción) | sí | los tres `Healthy` |
| 0 | `down` (producción) | sí | en `s15port` y al cerrar `s15check` (aquí con `-v`, por ser mío) |
| 0 | `up -d --build` / `down` (dev) | **no** | Es el stack de Salva; se probó en el brief 1 (`S15-1-dev-intact`) |
| 0 | `uv run python -m scripts.smoke …` | sí | ver §4 |
| 0 | `compose ps` | sí | `db`, `api` y `frontend` `Up (healthy)` |
| 1 | `curl.exe …8501/_stcore/health` | sí | `ok` |
| 1 | `curl.exe …8000/health/live` | sí | `{"status":"healthy"}` |
| 1 | `logs --tail 50 api` | sí | 38 líneas |
| 1 | `up -d --wait` (acción) | sí | los tres `Healthy` |
| 2 | `logs api \| Select-String llm_call_failed \| Select-Object -Last 5` | sí | `AuthenticationError` … `Fallback to ecss-fallback also failed` (con la clave falsa) |
| 3 | `… Select-String retrieval_failed …` | sí | `stage: database`, `gaierror` (con la base parada) |
| 3, 10 | `up -d --force-recreate --wait api` | sí | `Healthy`, ready 200 |
| 4 | `curl.exe -s -i …/health/ready` | sí | `503` con la base parada y `200` tras la acción |
| 4 | `ps db`, `logs --tail 30 db` | sí | `Up (healthy)` / 30 líneas |
| 4 | `… Select-String readiness_failed …` | sí | `TimeoutError` con la base parada; `InvalidPasswordError … password authentication failed` con la contraseña mal |
| 4 | `start db` + `up -d --wait` | sí | ready 200 |
| 5 | `ps -a init` | sí | `Exited (1)` con los artefactos ausentes; `Exited (0)` tras la acción |
| 5 | `logs init \| Select-String "guard_refused\|error"` | sí | `guard_refused`, `artefact embeddings.json is missing: mount data/processed/ into the container` |
| 5 | `up -d --wait` (acción) | sí | `init` `Exited (0)`, `corpus_already_loaded` |
| 6 | `docker ps -a --format …` | sí | `s15port-*` en `Created` |
| 6 | `docker compose ls -a` | sí | `s15port created(4)`. **Sin `-a` no salía**: corregido en el runbook |
| 6 | `down` del proyecto fallido + `up` | sí | contenedores y red de `s15port` eliminados |
| 7 | `ps api` | sí | `Up 24 seconds (healthy)` tras recrear |
| 8 | — | — | no tiene comando |
| 9 | `… Select-String prompt_tokens_high` | sí | 0 líneas, como se espera por debajo de 50.000 |
| 9 | `… Select-String llm_call_completed \| Select-Object -Last 10` | sí | **0 líneas**: la única `/query` pagada fue la del smoke, y su contenedor se recreó después (`S15-decisions-3.md` §8) |
| 9 | `… Select-String <ref> \| Select-String "llm_call_completed\|query_stages\|…"` | sí | `llm_call_failed` + `query_stages` (caso de la clave falsa) |
| 10 | cambiar la clave en `.env` | **no** con una clave real | Con una clave falsa, vía override, y `--force-recreate api` |
| 11 | `up -d --force-recreate --wait init api` con la contraseña rotada | sí | `{"status":"ready"}` |
| 11 | solo `api` recreada con la contraseña rotada | sí | **500 antes del arreglo, 503 después** (`S15-decisions-3.md` §6) |
| 12 | `logs api \| Select-String <ref>` | sí | ver §2 |
| 12 | `logs -t frontend \| Select-String <ref>` | sí | ver §2 |
| 13 | reiniciar Docker Desktop | **no** | Habría tirado los dos stacks; se ejecutó `docker info` |
| 14 | los de §12 | sí | — |

## 2. Síntomas inducidos

| Caso | Inducido | Mensaje del front | Referencia | Búsqueda en el log |
|---|---|---|---|---|
| `S15-3-db-down` | `stop db` | Searching the standards is not available right now. Please try again later. | `f126650b` | API: `retrieval_failed` (`stage=database`, `gaierror`) y `query_stages` (`outcome=ContextUnavailable`); front: `backend_request_failed status=503 reference=f126650b` |
| `S15-3-fake-key` | API con `ANTHROPIC_API_KEY` falsa y un modelo de respaldo inexistente | The language model provider did not respond. Please try again in a moment. | `5e741a7e` | API: `llm_call_failed` (`AuthenticationError`; `Fallback … also failed: NotFoundError`) y `query_stages` (`outcome=LLMCallFailed`, 1 intento `provider_failed`) |
| `S15-3-api-down` | `stop api` | The service cannot be reached right now. Please try again later. | `649be8e1` | API: nada (estaba parada). Front: `2026-11-24T16:19:37Z backend_request_failed error=ConnectionError reference=649be8e1` |

**Capturas:** `db_down_light_1440.png`, `fake_key_light_1440.png` y `api_down_light_1440.png`.

- La referencia va en su propia línea bajo el mensaje, en monoespaciada.
- Con la base parada, la cabecera dice «ECSS STANDARDS», sin el contador: tampoco pudo leer la
  lista de estándares, y es lo esperado.

**Por qué un modelo de respaldo inexistente:** con solo la clave de Anthropic falsa, el respaldo de
OpenAI responde y no hay 502. Quitar `OPENAI_API_KEY` rompería también los embeddings, y saldría un
503.

## 3. `X-Request-ID`

| Respuesta | Cabecera |
|---|---|
| `GET /health/live` 200 | `x-request-id: a7f647ef-…` |
| `POST /api/v1/query` 422 (`"x"`, demasiado corta) | `x-request-id: 09ce1428-…` |
| `GET /health/ready` 503 (base parada) | `x-request-id: 60ee3139-…` |
| `GET /nope` 404 | `x-request-id: 9832920f-…` |
| `GET /health/live` con `X-Request-ID: 11111111-2222-4333-8444-555555555555` | la misma, de vuelta |

## 4. Smoke

**Positivo**, contra producción (`s15check`), a la primera:

```
PASS  GET /health/live - HTTP 200
PASS  GET /health/ready - HTTP 200
PASS  question outside the catalog - 11 examples offered
PASS  POST /api/v1/query - HTTP 200, reference 42fb992d
PASS  served live - served_from=live
PASS  model was called - cost_usd=0.0023368499999999997
PASS  status in the enum - status=answered
PASS  a verified quote - 4 verified of 4 quotes
PASS  no error degradation - none
SMOKE PASSED
exit=0
```

**Negativo, sin coste**, con `--question` igual a un ejemplo del catálogo:

```
PASS  GET /health/live - HTTP 200
PASS  GET /health/ready - HTTP 200
FAIL  question outside the catalog - the smoke question is an example the catalog may serve: aborting
SMOKE FAILED
exit=1
```

No hubo `POST /api/v1/query` en el log de la API.

**Antes de la versión final**, en esa misma ejecución negativa, se vio que el log de `httpx` salía
por la salida y que la raya (—) se veía corrupta en la consola de Windows. Las dos cosas se
corrigieron antes del positivo.

## 5. Suite

- `uv run pytest`: 1.978 pasados.
- `ruff check .`: limpio.
- Los ficheros de test nuevos o tocados pasan también con solo `ANTHROPIC_API_KEY` falsa: 72
  pasados.

## Veredicto

Juicio del chat, 2026-11-24. **Brief 3 aceptado: 6/6 ok.**

| Comprobación | Veredicto | Razón |
|---|---|---|
| 1. Runbook | ok | Se ejecutaron todos los comandos salvo tres, y cada excepción tiene un motivo razonable (stack de Salva, clave real, reiniciar Docker). Ejecutarlos destapó dos mentiras que el runbook habría tenido: `compose ls` sin `-a` y `up --wait` dando «Healthy» con `init` fallado. Es justo el porqué de D3 |
| 2a. Base parada | ok | Mensaje accionable, referencia en el front y traza encontrada con esa referencia |
| 2b. Clave falsa | ok | Render revisado: mensaje del proveedor, referencia en monoespaciada en su propia línea y sin detalle técnico ni URL interna. El modelo de respaldo inexistente es una forma legítima de forzar el 502 |
| 2c. API parada | ok | Hay referencia también sin API, y solo es posible porque el id nace en el front |
| 3. `X-Request-ID` | ok | Presente en 200, 422, 503 y 404, y el id del cliente vuelve tal cual. **Diseño aceptado:** el id nace en el front y la API lo adopta solo si es un UUID; si no, genera el suyo. No deja pasar texto del cliente al log |
| 4. Smoke | ok | Verde en vivo (`served_from=live`, coste > 0, 4/4 citas `verified`), y el caso negativo aborta antes de consultar. El test de contrato contra `catalog.json` cubre las aprobadas no ofrecidas, que es mejor que el brief |

**Arreglo fuera de alcance aceptado:** un `PostgresError` al conectar (contraseña incorrecta) daba
500 en `/health/ready` y en `/query`, y ahora da 503. Es código anterior, y lo descubrió ejecutar el
runbook.

**Decisiones del chat sobre lo que CC deja abierto:**
- **`COMMANDS.md` sigue en `.gitignore`.** Es un fichero personal de Salva. Lo versionado para un
  tercero es `RUNBOOK.md` (operación) más `CLAUDE.md` y `ARCHITECTURE.md` (desarrollo). Ningún
  documento versionado enlaza a él, y así debe seguir.
- **El smoke se queda en `scripts/`. Lo que cambia es la regla de `CLAUDE.md`, no el fichero.**
  `scripts/catalog.py` y `scripts/feedback.py` ya son herramientas que se vuelven a ejecutar, así
  que la regla «`scripts/` no guarda herramientas reutilizables» ya no describía el repo. Nueva
  regla: `scripts/` tiene CLIs de operación reutilizables (`smoke`, `catalog`, `feedback`, listados
  en `CLAUDE.md`) y scripts de una sesión con prefijo de sesión (`s15_uat_*`, `pre_m6b_*`), que no
  se mantienen. Se quita la marca de excepción. Va en el commit del brief 4.
