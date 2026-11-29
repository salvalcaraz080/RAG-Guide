# S17 · Brief 1 — UAT y verificación

Todo ejecutado por CC; este brief no cambia UI ni comportamiento de `app/` y `frontend/`, así que no hay
capturas ni registros `uat/records.jsonl` (ningún caso de juicio). Veredicto del chat: pendiente.

## 1. `wc -l` antes y después

| Documento | Antes | Después |
|---|---|---|
| `.claude/CLAUDE.md` | 626 | **240** (objetivo «unas 200»: ver `S17-decisions-1.md` §2) |
| `ARCHITECTURE.md` | 3.220 | 3.103 (con §0 nuevo de ~45 líneas) |
| `README.md` | 59 | 102 |
| `RUNBOOK.md` | 497 | 497 |
| `corpus/RUNBOOK.md` | 1.049 | 1.054 |
| `CHANGELOG.md` | 4.205 | 4.233 (entrada nueva; historia, fuera de la regla) |

## 2. `grep -riE "máster|master|\bM[1-6]\b|brief"` en docs y código (sin CHANGELOG)

`grep -rniE "máster|master|\bM[1-6]\b|brief" --include=*.py --include=*.md --include=*.toml --include=*.yml --include=*.example --include=*.html --include=*.js .`
(sin `data/`, `.venv`, `.git`). Líneas:

| Zona | Antes | Después | Qué queda |
|---|---|---|---|
| Docs (`CLAUDE.md`, `ARCHITECTURE.md`, `README.md`, `RUNBOOK.md`, `corpus/RUNBOOK.md`, `COMMANDS.md`) | 68 | 16 | 14 en `CLAUDE.md`: el flujo vigente habla de «brief» (es la palabra del proceso, no del máster), y 2 en `COMMANDS.md` (de Salva). `ARCHITECTURE.md`, `README.md`, `RUNBOOK.md` y `corpus/RUNBOOK.md`: **0** |
| `app/` y `corpus/` (código) | 11 | 4 | `corpus/groundtruth/uat/records.py`: el campo `brief` del registro de UAT (identidad de datos) |
| Tests | 22 | 19 | falsos positivos: variables `m1`, `m2`… de `test_doc_pointers.py`, y `brief=1` de un registro de UAT de prueba |
| `scripts/` mantenidos | 71 | 26 | `ux_captures.py` y `ux_uat_records.py`: escenas y `--brief N` de la UX, claves de los registros |
| `scripts/archive/` | — | 45 | no se mantiene |

Por fichero de docs: `CLAUDE.md` 29 → 14; `ARCHITECTURE.md` 33 → 0; `README.md` 1 → 0; `corpus/RUNBOOK.md` 3 → 0.
Los 7 sitios de E2-10 (más 2 que halló el `grep`): 0 citas a M1/M2/M6 o «brief» en `app/`, `corpus/` y tests,
salvo las anteriores.

## 3. Suite, lint y gate (tras todos los cambios)

```
$ uv run ruff check .
All checks passed!

$ uv run pytest -q
2163 passed, 8 deselected, 1 warning in 41.11s          # antes: 2163 passed, 8 deselected: mismo número

$ uv run python -m corpus.groundtruth.generation.accepted gate
output_key cc22cc5ed0afcc6c · accepted by chat: S16 brief 5 verdict, 2026-11-26: CLOSED
  - component changed: settings.LLM_FALLBACK_MODEL
...
gate_exit=1
```

La guarda preregistrada («gate `OPEN`, salvo en la Tarea 5») se cumple: `OPEN` antes de la Tarea 5 y
`CLOSED` por el componente esperado, y solo ese. `accepted.json` sin tocar. Nueva clave y su identidad
completa, en `S17-decisions-1.md` §4: `bd42221b07a23663`.

```
$ uv run python -m scripts.catalog check
key bd42221b07a23663 · 13 entries · 13 not valid
```

## 4. Tarea 4: base de dev

Antes (auditoría): `alembic_version = 0006_feedback`, sin `request_log`.

1. `docker compose run --rm init` (imagen de 3 días, sin las migraciones nuevas): **no migró**
   (`0006`, `writable: ["feedback"]`). La imagen de `init` no monta `migrations/`.
2. `docker compose build init` y de nuevo `docker compose run --rm init`:

```
Running upgrade 0006_feedback -> 0007_request_log, request_log: one row per `/query` request, ...
Running upgrade 0007_request_log -> 0008_request_log_cost_view, request_log_cost_today: ...
{"role": "rag_ecss_app", "created": false, "writable": ["feedback", "request_log"], "event": "app_role_ready"}
{"input_fingerprint": "ab3fce8b5cb1a0d4", "chunks": 13695, "event": "corpus_already_loaded"}
```

Verificación en la base:

```
alembic_version                      0008_request_log_cost_view
to_regclass                          request_log | request_log_cost_today
grants de rag_ecss_app               request_log: INSERT · request_log_cost_today: SELECT ·
                                     feedback: INSERT,SELECT,UPDATE · corpus: SELECT
```

Humo (`uv run python -m scripts.smoke --base-url http://127.0.0.1:8000`): **una llamada real**, porque la
Tarea 5 había invalidado el catálogo y el humo del repo exige llamada.

```
PASS  GET /health/live · GET /health/ready
PASS  question outside the catalog - 11 examples offered
PASS  POST /api/v1/query - HTTP 200, reference adb9dbbb
PASS  served live · model was called - cost_usd=0.00313485 · status partial · 12 verified of 12 quotes
SMOKE PASSED
```

`request_log`: 1 fila (`served`, `live`, `claude-haiku-5-5`, 0,00313485 USD, 29.600 ms);
`request_log_cost_today` = 0,00313485; `docker logs` de la API: **0** `request_log_write_failed` y **0**
`cost_cap_unchecked` desde la migración. Coste de la pasada: **0,00313 USD**.

## 5. GitHub

`gh issue list --state all`: 75 issues. Milestones: F0 11 · F1 14 · F2 5 · F3 15 · F4 4; `watch`: 26 (sin
milestone). Etiquetas creadas: `watch`, `debt`, `docs`, `eval`, `ops`, `security`, `salva` (`bug` ya existía).
**Project: no creado** (scope `project` ausente del token; comando en `S17-decisions-1.md` §1).

## Veredicto

**Pasa (chat, 2026-11-28).** Las guardas se cumplen: misma suite, `ruff` limpio y el gate cerrado solo
por el componente esperado.
- **`CLAUDE.md` en 240 líneas:** se acepta. Las 40 de más son invariantes que condicionan el código; no
  se recortan.
- **§0 con las cifras vivas y los parámetros de calibración dentro de su argumento:** es el criterio
  correcto.
- **10 sitios de E2-10 frente a los 7 de la auditoría:** bien encontrados.
- **Reconstruir la imagen de `init` tras tocar migraciones:** bien detectado y documentado.
- **Catálogo y aceptación con la clave nueva:** el chat decide `rekey` con una lista blanca. Va en el
  brief 3.
- **Project:** pendiente del scope de `gh`. Acción de Salva, y CC lo crea en el brief 3.
- **Ramas mergeadas:** recomendación del chat, borrar las 17 locales (las remotas quedan). Lo decide
  Salva.
