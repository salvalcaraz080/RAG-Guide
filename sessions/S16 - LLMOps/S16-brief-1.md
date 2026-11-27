# S16 — Brief 1: modelos fijados a snapshot

> **Rama:** `s16-llmops`, creada desde `s15-llmops` **después** del commit de cierre de S15 (abajo).
> Sin push hasta diciembre (minutos de Actions agotados).
> **Coste real ≈ 0:** la resolución se hace con datos ya guardados o con el listado de modelos de
> los proveedores, que no consume tokens. Como mucho, una llamada mínima por proveedor si no hay
> otra forma (≤ 0,001 USD).
> **Contexto:** `S16-resumen.md` §1, §7 y §8 (H1).

## Precondición: commit de cierre de S15 (`S15-closing`)

`s15-llmops` termina en el brief 5 (`8da2f74`). Antes de nada, en `s15-llmops` y en un solo commit:

1. **Tooltip de «Partial answer»:** todavía dice que lo que falta no está en los estándares, lo
   contrario de lo que explica la guía «How to read an answer». Se reescribe para que coincida con
   la guía. Es cambiar una frase.
2. **Frase sobre el texto normativo:** «Normative text is binding» pasa a «states what is
   required; whether it binds your project depends on your contract».
3. **Registros de UAT** de los briefs 3, 4 y 5 de S15: de `pending` a `ok`.

Con la suite en verde, se commitea como `S15-closing` y se crea `s16-llmops` desde ahí.

## Objetivo

Que el modelo que responde cambie solo con un commit. Hoy `LLM_MODEL=claude-haiku-5-5` y
`LLM_FALLBACK_MODEL=gpt-6-luna` pueden ser alias, y el proveedor puede mover el modelo que hay
detrás sin que cambie nada en el repo.

## Decisiones

| # | Decisión | Porqué |
|---|---|---|
| D1 | **Averiguar a qué snapshot fechado resuelve cada nombre.** Por orden de preferencia: (a) el modelo que devolvió el proveedor en ejecuciones ya guardadas (artefactos del arnés, `catalog.json`, logs); (b) el listado de modelos de cada API (sin tokens); (c) una llamada mínima. Si un nombre **ya es** un snapshot fechado, se documenta y no se cambia | Fijar a ciegas podría cambiar el modelo que se usa hoy |
| D2 | **Fijar `LLM_MODEL` y `LLM_FALLBACK_MODEL` al snapshot fechado** en `app/config.py` y `.env.example`. Comprobar que `litellm.completion_cost` tiene precio para el nombre fechado: la observabilidad ya exige que `cost_usd` no salga `None` | Es el mismo modelo con otro nombre: cambia el control, no el comportamiento |
| D3 | **El catálogo y el cambio de nombre.** La clave de validez incluye `LLM_MODEL`, así que fijar el nombre invalida las entradas. Si D1 demuestra con datos guardados que cada entrada **se generó con ese mismo snapshot**, se añade a `scripts/catalog.py` un `rekey` explícito que recalcula las claves **solo** cuando el modelo que la entrada registró coincide con el fijado, y lo reporta entrada a entrada. Si alguna no lo demuestra, se queda inválida (sale del escaparate) y se regenera en el brief 5 junto a la línea base. **Nunca se recalcula una clave sin esa prueba** | La regla «nunca se sirve una respuesta vieja en silencio» no se negocia; renombrar sin pruebas la rompería |
| D4 | **Arranque con un nombre sin fecha: warning, no error.** Si `LLM_MODEL` o `LLM_FALLBACK_MODEL` no tienen forma de snapshot fechado, `Settings` registra un warning (`model_not_pinned`) al arrancar. No se bloquea: un nombre sin fecha puede ser legítimo para experimentar | La regla queda escrita en el código, no en la memoria de quien configure |
| D5 | **La retirada de un snapshot es un cambio de huella.** Se documenta en `ARCHITECTURE.md` (§3, seam de proveedor) y en `RUNBOOK.md` (síntoma: el proveedor retira el snapshot → error 404 o de modelo en `llm_call_failed` → elegir un snapshot nuevo, que dispara la puerta de evaluación del brief 6) | Es la migración forzada que el control de versiones no evita |

## UAT (por CC)

1. Tabla: nombre anterior → snapshot resuelto → fuente de la prueba (D1) → precio confirmado.
2. Catálogo: resultado de `rekey` entrada a entrada, o motivo por el que no se aplicó. `GET
   /api/v1/examples` antes y después (cuántas válidas).
3. Arranque con un nombre sin fecha en `-p s16check`: aparece `model_not_pinned`.
4. Suite en verde.

Si D1 no resuelve un nombre de forma concluyente, **CC no fija ese nombre**: reporta y para.

## Entregables

- Commit `S15-closing` en `s15-llmops`.
- `S16-decisions-1.md` y `S16-uat-1.md`.
- `app/config.py`, `.env.example`, `scripts/catalog.py` si aplica D3, `ARCHITECTURE.md`,
  `RUNBOOK.md`, `CHANGELOG.md`.
- **Un commit** en `s16-llmops`.

## Qué NO hacer

- No cambiar de modelo: solo fijar el que se usa hoy.
- No regenerar el catálogo ni pasar el arnés (brief 5).
- No tocar timeouts ni reintentos.
