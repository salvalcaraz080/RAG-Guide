# S16 — UAT del brief 1: modelos fijados a snapshot

## Cómo se ejecutó

- **Script:** `scripts/s16_uat_1.py`, con `evidence` y `records`. No consume tokens: los listados
  de modelos son gratis, y las dos llamadas mínimas a OpenAI, hechas una vez a mano, quedan como
  observación registrada.
- **Stack:** `-p s16check` con la imagen de producción construida del árbol del brief. La API se
  importó (`python -c "import app.main"`, el mismo camino que el arranque de uvicorn) con
  `run --rm --no-deps`, sin base y sin `init`. Al final, `down`, sin volúmenes que borrar.
  `/examples` se pidió al stack de dev de Salva, que estaba en marcha con el código montado y se
  reinició (`restart api`).
- **Coste:** < 0,0001 USD (2 × 13 tokens de OpenAI).
- **Evidencia:** `data/groundtruth/generation/runs/uat_s16_1_20261125.json`.
- **Registros:** `S16-1-*` en `records.jsonl`, `pending`.

## 1. Resolución de cada nombre

| Nombre anterior | Snapshot resuelto | Prueba (D1) | Precio en LiteLLM |
|---|---|---|---|
| `claude-haiku-5-5` | `claude-haiku-5-5` (snapshot sin fecha) | Control: Models API `claude-haiku-4-5` → `claude-haiku-4-5-20251001`. Este nombre → `claude-haiku-5-5`. 1.564 respuestas guardadas con `model` = `claude-haiku-5-5` | 1e-07 USD/token de entrada |
| `gpt-6-luna` | `gpt-6-luna` (snapshot sin fecha) | Control: una respuesta a `gpt-5.4-nano` trae `gpt-5.4-nano-2026-03-17`. Este nombre → `gpt-6-luna`. Listado: `gpt-5.4-nano` tiene variante fechada; `gpt-6-luna`, ninguna | 1e-07 USD/token de entrada |

**Resultado:** ninguno se cambia (D2) y la configuración sigue igual.

## 2. Catálogo

`rekey` **no se aplicó**: no cambia ningún nombre, así que no hay clave que recalcular.

| | Antes (cierre de S15, `S15-uat-4.md`) | Después |
|---|---|---|
| `scripts.catalog check` | `cc22cc5ed0afcc6c`, 13 entradas | `cc22cc5ed0afcc6c · 13 entries · 0 not valid` |
| `GET /api/v1/examples` | 11 ofrecidas, 8 temas | `examples` 11, `topics` 8, `areas` 1, `stale` 0, `checked` true |

## 3. Arranque con un nombre sin fecha (`-p s16check`)

| `LLM_MODEL` | Salida del arranque |
|---|---|
| `claude-haiku-4-5` (alias) | `{"setting": "LLM_MODEL", "model": "claude-haiku-4-5", "event": "model_not_pinned", "level": "warning", …}`, y el arranque sigue |
| `claude-haiku-5-5` (snapshot) | ningún evento |

**Desviación del brief** (decidida con Salva, `S16-decisions-1.md` §D4): el aviso salta con un
nombre que no lleva fecha **y** no está en `PINNED_UNDATED_MODELS`. Con la regla literal del brief
saltaría también con `claude-haiku-5-5`.

## 4. Suite

`uv run pytest -q`: **2.013 pasados**, 8 deseleccionados (`real_llm`). `ruff check .`: limpio.
Tests nuevos en `tests/app/test_config.py`: nombres fijados (dos sin fecha verificados y dos
fechados, uno de cada proveedor), alias no fijados, defaults sin aviso, y un alias que se señala
sin rechazarse.

## Veredicto

Pendiente del chat.
