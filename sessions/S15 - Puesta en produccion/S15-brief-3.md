# S15 — Brief 3: operabilidad (runbook, smoke test y errores legibles)

> Rama `s15-llmops`, después del brief 2b. **Sin push hasta diciembre** (minutos de Actions
> agotados; ver brief 2b).
> **Coste real ≤ 0,05 USD:** el smoke test hace una `/query` real, y se permiten hasta dos
> ejecuciones (la de la UAT y una repetición si la primera falla por algo ajeno al smoke).
> Contexto: `S15-resumen.md` §2, §5 y §7 (H6) y `S15-decisions-1.md` §8 (incidencias que van al runbook).

## Objetivo

Que alguien que no escribió el sistema pueda devolverlo a servicio con una lista. Que un
despliegue se compruebe de punta a punta con un comando. Y que el usuario, ante un fallo, vea qué
ha pasado y una referencia que el operador pueda buscar en los logs.

## Decisiones

| # | Decisión | Porqué |
|---|---|---|
| D1 | **`RUNBOOK.md` en la raíz del repo**, en el idioma del resto de la documentación del repo. Formato de lista para el pánico, una sección por síntoma: **síntoma → qué mirar (comando) → causa probable → acción (comando) → qué esperar**. Sin prosa ni porqués: el porqué está en `ARCHITECTURE.md`, y el runbook enlaza a la sección cuando haga falta. Al principio, los prerrequisitos (`.env` con las variables de `.env.example`, y `data/processed/` copiado: no está en git) y los comandos de las dos formas (dev y producción) | Hueco H6: hoy no hay nada para el lector que opera |
| D2 | **Síntomas mínimos.** CC añade los que encuentre y no quita ninguno: (1) el front no carga o dice que no llega al backend; (2) respuesta con error del proveedor (502), causa en `llm_call_failed`; (3) error de búsqueda (503), causa en `retrieval_failed` y su `stage`; (4) `/health/ready` 503, la base no responde; (5) `init` falla (`guard_refused`: falta `data/processed/` o no coincide la huella); (6) `up` falla al publicar un puerto: contenedores creados sin red, se bajan antes de reintentar; dev y producción no caben a la vez; (7) las conversaciones se pierden tras un reinicio (**comportamiento esperado**, enlace a §7); (8) el primer bloque de respuesta tarda unos 4 s tras desplegar (**esperado**); (9) coste o tokens altos: cómo leer `prompt_tokens_high`, `cost_usd` y `query_stages` de una petición; (10) rotar la clave del LLM; (11) rotar `APP_DB_PASSWORD` (`init` la reasigna); (12) cómo encontrar la traza completa de una petición a partir de su referencia (D4) | Son los fallos conocidos, incluidos los dos que se observaron en el brief 1 |
| D3 | **Cada comando del runbook se ha ejecutado al menos una vez** contra el stack, salvo los destructivos o los que tocan claves reales. Esos se ejecutan en el proyecto aparte `-p s15check`, con claves falsas, o se marcan como «no ejecutado» con el motivo | Un runbook con comandos sin probar miente justo el día que se necesita |
| D4 | **La referencia de la petición viaja hasta el usuario.** La API devuelve el `request_id` en una cabecera `X-Request-ID` en **todas** las respuestas, también en los errores. El front, cuando muestra un error, añade «Reference: `<8 primeros caracteres>`». En el log basta con filtrar por ese prefijo (el runbook dice cómo) | El paso «escalar con el ID de la petición» solo funciona si el usuario ve el ID. Hoy el `request_id` existe solo en el log |
| D5 | **Mensajes de error por tipo**, en `frontend/errors.py`. Ahora 502, 503 y 500 se muestran todos como «The service failed (HTTP …)». Mensajes en inglés, cortos y accionables: 502 → el proveedor del modelo no respondió, reintentar en un momento; 503 → la búsqueda en los estándares no está disponible ahora mismo; 500 → error interno; sin conexión o timeout → no se llega al servicio. El 422 conserva su tratamiento actual. Todos llevan la referencia de D4 | El usuario no puede hacer nada útil con un código HTTP, pero sí con «reintenta en un momento» frente a «está caído» |
| D6 | **Smoke test, `scripts/smoke.py`** (`uv run python -m scripts.smoke --base-url …`), para correr **a mano tras desplegar**, nunca en CI. Pasos: `/health/live` 200, `/health/ready` 200 y una `/query` real. **La pregunta es fija y no puede estar en el catálogo:** el script lee `/examples` y aborta si está, porque una respuesta del catálogo no llama al modelo y el smoke pasaría sin probar nada. Además comprueba en la respuesta que hubo llamada al modelo (`cost_usd` no nulo y mayor que 0). **Aserciones de estructura, no de contenido:** `status` dentro del enum, al menos una cita con veredicto `verified` y ningún `degradations` de tipo error. Sale con código 0 o 1, con una línea por comprobación y la referencia de la petición | Responde a «¿funciona este despliegue de punta a punta?» sin juzgar la calidad, que es de S16 |
| D7 | **`COMMANDS.md` se actualiza:** quitar lo desfasado (Redis, `/health` como única sonda) y enlazar al runbook. Lo que sea de operación se mueve al runbook; `COMMANDS.md` se queda con los comandos de desarrollo | Dos documentos con el mismo tema y uno desfasado es el «documento que miente» del art. 2 |

## UAT (por CC)

1. **Runbook:** una tabla con cada comando del runbook → ejecutado o no (con el motivo) → salida
   resumida.
2. **Síntomas inducidos en `-p s15check`**, cada uno con captura del front (claro, 1440 px) y la
   referencia buscada en el log:
   - base parada → 503 de retrieval (o el error que salga, anotarlo);
   - clave del LLM falsa en ese proyecto → 502;
   - API parada → error de conexión.

   En las tres: el mensaje del front es el de D5, lleva la referencia, y el comando del runbook
   encuentra la traza con ella.
3. **`X-Request-ID`** presente en una respuesta 200, en una 422 y en una 503.
4. **Smoke** contra el stack de producción: verde, con la salida completa. Y un caso negativo sin
   coste: con una pregunta del catálogo, aborta antes de consultar.
5. Registros de UAT para los casos del punto 2, como `pending`, que juzga el chat.

Si una comprobación falla y no se arregla dentro del alcance de su decisión, **CC no itera**:
reporta el porqué y para.

## Entregables

- `S15-decisions-3.md` y `S15-uat-3.md`.
- `RUNBOOK.md`, `COMMANDS.md`. `ARCHITECTURE.md` §3 (cabecera `X-Request-ID`, errores en el front)
  y §6 (smoke). `CLAUDE.md` con el runbook y el smoke. Una entrada en `CHANGELOG.md`.
- **Un commit** en `s15-llmops`, sin push.

## Qué NO hacer

- No tocar timeouts, reintentos ni fallback (brief 4).
- No añadir alertas, dashboards ni monitorización de calidad (S16).
- No meter el smoke en CI.
- No escribir la guía de usuario («How to read an answer»): es el brief 5.
