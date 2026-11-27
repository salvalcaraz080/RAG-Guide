# S16 — Brief 1b: remates del brief 1

> Rama `s16-llmops`, antes del brief 2. Sin push. **Coste real 0.**
> Contexto: `S16-decisions-1.md` («Qué queda abierto») y `S16-uat-1.md`.

## Veredicto del brief 1

**`ok`** en las cuatro comprobaciones. La prueba con control (un alias conocido del mismo
proveedor que sí se resuelve) es justo lo que hacía falta, y la desviación de D4 (lista de
snapshots sin fecha verificados) es mejor que la regla literal del brief.

## Tareas

1. **Tooltip de autoridad `normative`** en el panel de fuentes (`frontend/presentation.py`,
   `AUTHORITY_TIPS`): «binding text of a standard» pasa a **«Text that states requirements; it
   binds your project only if your contract makes the standard applicable.»** Es el mismo arreglo
   que la frase de About en `S15-closing`. Si un test fija la cadena, se actualiza con ella.
2. **Registros `S16-1-*`** en `records.jsonl`: de `pending` a `ok`, con `judge = chat` y la razón de
   cada comprobación tomada de `S16-uat-1.md`.
3. **Riesgo residual en `ARCHITECTURE.md` §3, «Modelos fijados a snapshot»**, una frase: con un
   snapshot sin fecha, la respuesta repite el nombre, así que un cambio de modelo del lado del
   proveedor no se ve en `model_used`. Lo detectan los KPIs del informe operativo (brief 3) y la
   puerta de evaluación (brief 6), no la configuración.

## Entregables

- **Un commit** en `s16-llmops`. Una línea en `CHANGELOG.md`. No hace falta
  `S16-decisions-1b.md` ni UAT nueva: es texto y registros.

## Qué NO hacer

- No investigar el log del contenedor de dev (anotado en `S16-decisions-1.md`): si vuelve a
  pasar, el brief 2 deja la traza en la base.
