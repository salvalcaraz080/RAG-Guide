# S16 — Decisiones del brief 2: `request_log`, el registro persistente por petición

> **Hecho:** D1–D8. Un commit en `s16-llmops`, **sin push**.
>
> **Coste real: 0,0021 USD**, una `/query` en vivo. El resto de la UAT sale del catálogo o de
> errores inducidos, sin llamar al modelo.
>
> **La UAT encontró dos fallos míos, arreglados dentro de D2 y D4 y comprobados de nuevo sin
> llamar al modelo:**
> - la fila de un error guardaba el JSON `null` en lugar de `NULL` de SQL;
> - `request_log_write_failed` volcaba al log la `INSERT` con la pregunta y la respuesta.
>
> **Desviación:** el 503 de la UAT se indujo quitando a la API el `SELECT` del corpus, no parando
> la base. Con la base parada, la fila no puede escribirse en esa misma base (§UAT).

Etiquetas: **[agnóstico]** vale para cualquier sistema LLM servido; **[dominio]** es propio de
RAG-ECSS.

---

## D1. Tabla `request_log`, una fila por `/query` — [agnóstico]

- **Migración `0007`.** Deja fila toda petición que llega al handler: respondida en vivo, servida
  desde el catálogo o terminada en error (400, 404, 500, 502, 503, 504, y también un 500 sin tipo).
- **Lo que no deja fila:**
  - Un 422 de validación del cuerpo, porque FastAPI lo responde antes de llegar al handler. Es una
    petición sin efecto ni coste.
  - `/search`, `/feedback` y `/health/*`, como pide el brief.
- **El router se reorganiza** para escribir la fila en cualquier desenlace:
  - `_ERROR_STATUS` mapea cada fallo tipado a su código;
  - un fallo sin tipo se relanza tal cual, y lo sigue convirtiendo en 500 el middleware;
  - los códigos y los mensajes no cambian (la suite previa pasa entera).

## D2. Columnas — [agnóstico]

| Grupo | Columnas |
|---|---|
| Identidad | `id`, `request_id`, `session_id`, `response_id`, `created_at` |
| Desenlace | `served_from` (`live`/`catalog`; `NULL` si falló antes de decidirlo), `outcome` (`served` o el tipo de la excepción), `http_status` |
| Respuesta | `declared_status`, `status`, `gap_kinds`, `degradations` (sus `kind`), `needs_review` |
| Modelo | `model_used`, `fallback_used`, `llm_attempts` (con su `outcome`), `schema_attempts` |
| Citas | `verified`, `misattributed`, `modal_edit`, `not_found_quotes`, `invalid_ref`, `unsourced`, `reassignments` |
| Coste y tiempo | `cost_usd`, `latency_ms`, `stages_ms` |
| Sistema | `output_key`, `eval_mode` |
| Contenido | `question`, `response` (el `QueryResponse` servido, en JSONB) |

- **`id` lo genera la API (uuid), no una secuencia.** Con solo `INSERT` (D6), una secuencia
  pediría `USAGE` y un `RETURNING` pediría `SELECT`. `request_id` no es la clave porque llega del
  cliente: dos peticiones con el mismo `X-Request-ID` no deben chocar.
- **«Retiradas»** son `invalid_ref`, los refs fuera de rango que se retiran; las reasignaciones se
  cuentan aparte.
- **`output_key` es `catalog.key`**, el mismo valor que el catálogo calcula al arrancar (lifespan),
  no otro cálculo. Es `NULL` mientras no se conoce.
- **Un error guarda lo que se sabe:**
  - `outcome`, `http_status`, los intentos del modelo y las etapas cronometradas;
  - `cost_usd` queda en `NULL`: el coste de un intento fallido no se conoce, y `0` mentiría.
  - El brief 3 decide si lo necesita para el tope de coste.
- **Fallo encontrado en la UAT:** SQLAlchemy guarda el `None` de una columna JSONB como el JSON
  `null`, y `response IS NULL` no encontraba los errores. Las tres JSONB anulables pasan a
  `none_as_null=True`, con su test.

## D3. Los recuentos de cita, antes de reparar — [agnóstico]

**Ya existían en el punto correcto y no hubo que exponer nada.** `verify` cuenta cada veredicto
al validar la cita sobre la salida cruda del modelo, antes de que se retire un ref, se reasigne una
cita o se oculte una repetida. Esos contadores (`Verification`) son los que lee
`citations_validated` y los que viajan en `QueryResponse.verification`. La fila los copia de ahí.

Un test lo fija con una salida que trae una cita verificada, una que no está en su cláusula y un
ref fuera de rango: la fila cuenta 1 / 1 / 1 y `needs_review`. Que lo servido esté limpio no
cambia la fila.

## D4. Fuera del camino de la respuesta, y degradable — [agnóstico]

- **La escritura:**
  - Va después de componer la respuesta o de convertir el error, `await`ada en el router y con un
    tope de **2 s** (`WRITE_TIMEOUT_SECONDS`).
  - Cualquier fallo (permiso, base caída, escritura colgada, fila que no se puede construir) se
    registra como `request_log_write_failed` y **no cambia la respuesta ni el código**.
  - Una escritura correcta deja `request_log_written` con su duración, que es la medida de la
    comprobación 6.
- **Por qué no una tarea en segundo plano.** `BackgroundTasks` no corre cuando el router lanza
  `HTTPException`, que es justo el caso de un error. Una tarea suelta necesitaría su propio
  ciclo de vida. Una inserción mide 15–25 ms, así que esperarla es más simple y no se nota.
- **Coste aceptado:** con la base parada, la escritura agota el tope y ese 503 tarda **2 s más**
  (medido: 2.001 ms). Pasa solo cuando la base ya ha fallado.
- **Fallo encontrado en la UAT:** el mensaje de SQLAlchemy lleva la `INSERT` con sus parámetros,
  es decir, la pregunta y la respuesta entera, y eso acababa en el log. Ahora se registra solo el
  error del driver (`exc.orig`), con su test. Los eventos de structlog no se tocan (Qué NO hacer).

## D5. Nada del lector — [agnóstico]

Ni IP, ni user-agent, ni identificador, como en `feedback`; un test lo comprueba. La pregunta
**sí** se guarda (D2, contenido): por eso hay retención (D7).
`ARCHITECTURE.md` §3, «Superficie de exposición del log», dice ahora que pregunta y respuesta van a
la base y no al log.

## D6. La API solo inserta — [agnóstico]

`bootstrap.WRITABLE_TABLES` gana `"request_log": "INSERT"`. `init` lo aplica como hasta ahora: un
`REVOKE ALL` primero y los permisos después, así que el resultado es exacto. Medido tras `init` en
`s16check`: `request_log|INSERT` y nada más. Leer y purgar se hace con la credencial de propietario:
`psql` en el contenedor de la base (RUNBOOK §12) y `scripts/request_log.py` desde el host.

## D7. Retención y purga manual — [agnóstico]

- `REQUEST_LOG_RETENTION_DAYS` (90, ≥ 1) en `Settings`, `.env` y `.env.example`.
- `uv run python -m scripts.request_log purge [--days N]` borra las filas con `created_at` anterior
  a `now() - N días`, con el reloj de la base, y dice cuántas.
- No hay cron: la purga es una operación de Salva (RUNBOOK §16). En la UAT solo corrió en
  `s16check`.

## D8. `LLM_EVAL_MODE` — [dominio]

El arnés llama a `answer_query` y no pasa por el router, así que no deja filas. Una `/query` con
el modo activo se registra con `eval_mode = true`; un test lo comprueba.

## Qué queda abierto

- **Tu stack de desarrollo:** con el código montado y `--reload`, la API ya corre el router nuevo,
  pero tu base no tiene la `0007`. Hasta que pase `init`
  (`docker compose up init`, o `up -d` entero), cada `/query` deja
  `request_log_write_failed` (tabla inexistente) y responde igual. No lo he tocado: es tu proyecto
  de Compose.
- **El coste de los errores** no llega a la fila (`NULL`). Lo decide el brief 3 si el tope de coste
  lo necesita.
- **El 503 con la base parada no deja fila**, por construcción: solo deja el evento en el log.
