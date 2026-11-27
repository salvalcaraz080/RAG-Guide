# S16 — Brief 2: `request_log`, el registro persistente por petición

> Rama `s16-llmops`, después del brief 1. Sin push.
> **Coste real ≤ 0,01 USD:** una `/query` en vivo para la UAT (el resto, desde el catálogo o con
> errores inducidos, no gasta tokens).
> **Contexto:** `S16-resumen.md` §5 y §9 (H2); `ARCHITECTURE.md` §3, «Observabilidad operacional» y
> «Feedback de lectores».

## Objetivo

Que cada petición a `/query` deje una fila persistente con la que se pueda **monitorizar** (brief 3)
y **reconstruir** después qué se respondió y por qué. Hoy todo eso vive en la salida del contenedor
y se pierde con él.

## Decisiones

| # | Decisión | Porqué |
|---|---|---|
| D1 | **Tabla `request_log` en Postgres** (migración `0007`), una fila por petición a `/query`: servida, servida desde el catálogo o terminada en error. No se registran `/search`, `/feedback` ni `/health/*` | Es la petición que gasta y la que responde al usuario |
| D2 | **Columnas** (CC ajusta nombres y tipos): `request_id`, `session_id`, `response_id`, `created_at`, `served_from`, `outcome` (`served` o el tipo de error, con su código HTTP), `status` declarado y servido, tipos de hueco, `degradations`, `model_used`, `fallback_used`, intentos con su `outcome`, reintentos por esquema, recuentos de veredictos de cita (`verified`, `misattributed`, `modal_edit`, `not_found`, `invalid_ref`, retiradas, `needs_review`), `cost_usd`, `latency_ms`, `stages_ms`, **la identidad de salida** (la misma clave de validez que usa el catálogo, calculada una vez al arrancar) y `eval_mode`. **Contenido:** la pregunta y el `QueryResponse` servido | Las columnas son las señales del informe; el contenido es lo que permite reconstruir una respuesta y muestrearla para revisión |
| D3 | **Los recuentos de cita se toman antes de que el guardrail retire o repare nada.** Si hoy solo existen después, se exponen desde el mismo punto que alimenta `citations_validated` | Es el KPI de alucinación: el guardrail limpia la salida y esconde que el modelo empeoró |
| D4 | **Fuera del camino de la respuesta y degradable.** La fila se escribe después de componer la respuesta (o de convertir el error), y un fallo al escribir solo registra `request_log_write_failed` y **nunca** cambia la respuesta ni el código | Observabilidad: su ausencia cambia el coste de operar, no la respuesta |
| D5 | **Nada del lector:** ni IP ni identificador, como en `feedback` | Mismo criterio que S15 |
| D6 | **Rol de mínimo privilegio:** la API tiene solo `INSERT` en `request_log`. La lectura (informe, purga) usa la credencial de `init` o de administración, fuera de la API. `init` lo aplica como hoy: exacto, no acumulativo | La API no necesita leer su propio registro |
| D7 | **Retención:** `REQUEST_LOG_RETENTION_DAYS` (por defecto 90) y `scripts/request_log.py purge`, que borra las filas más antiguas y dice cuántas. **La purga es manual** (está en el runbook) y en la UAT solo se ejecuta en `-p s16check` | Las preguntas de un ingeniero pueden revelar trabajo propietario. Borrar datos es una operación de Salva |
| D8 | **`LLM_EVAL_MODE`:** el arnés llama a `answer_query` y no pasa por aquí. Si una `/query` llega en modo evaluación, se registra con `eval_mode=true`, para que el informe la separe | Las ejecuciones de evaluación no deben mezclarse con el tráfico |

## UAT (por CC)

En `-p s16check`, con su volumen propio:

1. Una `/query` en vivo, una servida desde el catálogo y una con la base parada (503). Las tres
   dejan su fila; mostrarlas (sin el payload entero).
2. **Reconstrucción:** a partir del `request_id` de la primera, sacar de la tabla la pregunta, la
   respuesta servida, las citas y la identidad de salida.
3. **Degradable:** con `INSERT` revocado a la API, `/query` responde igual y aparece
   `request_log_write_failed`.
4. **Privilegio:** con la credencial de la API, `SELECT` y `DELETE` sobre `request_log` fallan.
5. **Purga:** con filas antiguas sembradas, `purge` borra solo esas.
6. Latencia: la escritura añade menos de 50 ms a la petición (medido con `query_stages`).

Si una comprobación falla y no se arregla dentro del alcance de su decisión, **CC no itera**:
reporta y para.

## Entregables

- `S16-decisions-2.md` y `S16-uat-2.md`.
- Migración `0007`, almacén con su versión en memoria para la suite, `scripts/request_log.py`.
- `ARCHITECTURE.md` §3 (sección nueva) y §6, `RUNBOOK.md` (purga, y cómo encontrar la fila de una
  referencia), `.env.example`, `CHANGELOG.md`.
- **Un commit** en `s16-llmops`.

## Qué NO hacer

- No escribir el informe ni el tope de coste (brief 3).
- No tocar el proyecto de Compose de Salva: ni `down -v` ni borrar su volumen.
- No quitar los eventos de structlog: siguen siendo la traza en vivo.
