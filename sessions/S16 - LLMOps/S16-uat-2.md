# S16 — UAT del brief 2: `request_log`

## Cómo se ejecutó

- **Stack:** `-p s16check` con su volumen propio (`s16check_pgdata`, vacío al empezar) y un
  override fuera del repo que mueve los puertos a 5433 (base) y 8001 (API), sin frontend. El tuyo
  siguió en marcha y sin tocar. `init` corrió completo: 7 migraciones, el rol de la API y 13.695
  chunks. El catálogo cargó con la clave `cc22cc5ed0afcc6c` (13 entradas, 0 caducadas). Al final,
  `down` sin `-v`; el volumen sigue ahí y es de `s16check`.
- **Script:** `scripts/s16_uat_2.py`, con tres órdenes:
  - `evidence`: todas las comprobaciones;
  - `recheck`: repite sin llamar al modelo las dos que encontraron un fallo;
  - `records`: escribe los registros.
- **Coste:** **0,0021 USD**, la única `/query` en vivo.
- **Evidencia:** `data/groundtruth/generation/runs/uat_s16_2_20261125.json`.
- **Registros:** los 7 `S16-2-*` en `records.jsonl`, con veredicto `pending`.

## 1. Tres peticiones, tres filas

Las tres filas, sin el payload:

| Petición | HTTP | `served_from` | `outcome` | `status` | `verified` | `cost_usd` | `latency_ms` | `output_key` | `response` |
|---|---|---|---|---|---|---|---|---|---|
| En vivo (`5e25375b`) | 200 | `live` | `served` | `partial` | 3 | 0,00214 | 18.180 | `cc22cc5ed0afcc6c` | sí |
| Catálogo (`b985f689`) | 200 | `catalog` | `served` | `answered` | 17 | 0 | 3,6 | `cc22cc5ed0afcc6c` | sí |
| 503 (`6de2e53f`) | 503 | `live` | `ContextUnavailable` | — | — | — | 1.540 | `cc22cc5ed0afcc6c` | ver abajo |

En las tres filas: `model_used` es `claude-haiku-5-5` donde hubo respuesta, `eval_mode` es
`false`, y `misattributed`, `modal_edit`, `not_found_quotes`, `invalid_ref` y `unsourced` son 0.

**Cómo se indujo el 503 (desviación del brief):** quitando a la API el `SELECT` sobre `chunks`, no
parando la base. Con la base parada, la fila de ese 503 no puede escribirse en esa misma base. Ese
caso se comprobó aparte, en el 3, y deja solo el evento en el log.

**Fallo encontrado:** la fila del 503 tenía `response IS NOT NULL`. Guardaba el JSON `null`, no
`NULL` de SQL. Arreglado y repetido sin llamar al modelo (`recheck`): `response IS NULL` da `t`.

## 2. Reconstrucción por `request_id`

Por el `request_id` de la respuesta en vivo, la tabla devuelve:

- la pregunta;
- la respuesta servida;
- las citas `[10]`, `[8]` y `[1]`;
- el estado `partial`;
- la identidad de salida `cc22cc5ed0afcc6c`.

**Las cuatro piezas coinciden** con el cuerpo que recibió el cliente: pregunta, `answer`,
`citations` y `status`, todas `true`.

Las consultas del RUNBOOK §12 se probaron en PowerShell 5.1 con la referencia `5e25375b`.

## 3. Degradable

| Caso | Respuesta | Comparación | Log |
|---|---|---|---|
| `INSERT` revocado, pregunta del catálogo | 200 | **el mismo cuerpo** que la primera vez, salvo `latency_ms` | `request_log_write_failed` (`InsufficientPrivilegeError`), sin fila |
| Base parada, pregunta en vivo | 503 | mismo código y mismo `detail` que el 503 del caso 1 | `request_log_write_failed` (`TimeoutError`, 2.001 ms) |

- **Fallo encontrado:** en el primer caso, el evento llevaba la `INSERT` con sus parámetros,
  incluidas la pregunta y la respuesta.
- **Tras el arreglo** (`recheck`), el evento solo dice `permission denied for table request_log`
  (`carries_question` y `carries_statement`, los dos `false`).
- **Con la base parada**, el tope de 2 s se cumple: ese 503 tarda 2 s más.

## 4. Privilegio

Con la credencial de la API, `rag_ecss_app`:

- `SELECT count(*) FROM request_log`: `permission denied for table request_log`.
- `DELETE FROM request_log`: `permission denied for table request_log`.
- Permisos de la API sobre la tabla tras `init`: solo `INSERT`.

## 5. Purga

- **Sembrado:** tres filas como propietario, dos con 100 días y una con 89.
- **Orden:** `scripts.request_log purge`, desde el host con la credencial de propietario y la
  retención por defecto (90).

| | Total | Sembradas | Reales |
|---|---|---|---|
| Antes | 6 | 3 | 3 |
| Después | 4 | 1 | 3 |

Salida: `2 request_log rows older than 90 days deleted`. Queda solo `uat-seed-recent`.

## 6. Latencia de la escritura

| Petición | `request_log_written.ms` | `query_stages.total_ms` | Cliente |
|---|---|---|---|
| En vivo | 24,3 | 18.180 | 18.307 ms |
| Catálogo | 24,8 | — (no pasa por el pipeline) | 217 ms |
| 503 | 15,5 | 1.540 | 1.619 ms |

**Por debajo de 50 ms** en las tres. Nota: tras reiniciar la API, la primera escritura fallida del
`recheck` tardó 162 ms, porque abre la conexión del pool. No es el caso medido.

## 7. Suite

`uv run pytest -q`: **2.036 pasados**, 8 deseleccionados (`real_llm`). `ruff check .`: limpio.

Tests nuevos:
- `tests/app/test_request_log.py` (22):
  - filas en vivo, del catálogo y de error (400, 404, 502, 503), y el 422 sin fila;
  - recuentos antes de reparar, ids de sesión, nada del lector y `eval_mode`;
  - escritura fallida, colgada o sin poder construir la fila, sin efecto en la respuesta;
  - log sin contenido y `NULL` de SQL;
  - sentencia de purga.
- En `test_bootstrap.py`: `request_log` solo con `INSERT`.
- En `test_data_layer.py`: la tabla registrada.

## Veredicto

Pendiente del chat.
