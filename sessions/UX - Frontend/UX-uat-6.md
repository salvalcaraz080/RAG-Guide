# UX — UAT del brief 6: feedback del usuario

**Por API**, contra el stack levantado con la migración `0006_feedback` aplicada:
`scripts/ux_uat_6.py rate`, `lost` (tras reiniciar el `api`) y `eval` (con `LLM_EVAL_MODE=true`
mediante un override de Compose, después restaurado). Todas las respuestas valoradas son del
catálogo: **coste 0**.

**En el navegador**, con capturas de Playwright: `scripts/ux_captures.py --brief 6 --live`, en
claro y oscuro, a 1440 y 390 px. La escena de sesión perdida reinicia el `api` y solo se hizo en
claro a 1440. Las capturas están en `data/groundtruth/uat/screens/ux/brief-6/` (selección), los
pasos en `metrics.json` y el contraste en `axe.json`.

Los resultados están en `data/groundtruth/generation/runs/uat_ux_6_20261106.json`. Hay un registro
por caso con `verdict = pending` (`records check`: 75 válidos). **Juzga el chat.**

## Casos

| Caso | Premisa | Qué comprobó CC |
|---|---|---|
| `UX-6-perfect` | «Perfect» se guarda al momento con el payload servido, como candidata | 200, `final: false`. En la fila: `payload->>'response_id'` igual a la clave y los 13 átomos de contexto servidos. `export` contra Postgres escribe la candidata con su verbatim y `verdicts.json` |
| `UX-6-change` | «Perfect» se puede bajar con un comentario; enviado el comentario, es definitiva | «Perfect» → «Poor» con comentario: 200, `final: true`, misma fila (`updated_at > created_at`). Otra «Perfect» después: **409** |
| `UX-6-flagged` | «Poor» sobre una respuesta del catálogo la marca para revisión sin retirarla | `flagged: true` en la respuesta y en la fila. `feedback list` la marca `FLAGGED` y muestra el comentario. La entrada sigue en `/examples` |
| `UX-6-no-comment` | «Could be better» sin comentario se acepta | 200, `comment` NULL, `flagged: false` |
| `UX-6-unknown` | Se rechazan la respuesta de otra sesión, un id desconocido y un comentario de más de 2.000 caracteres | 404, 404 y **422** (`string_too_long`) |
| `UX-6-lost` | Con la sesión perdida se rechaza con 404 y se avisa de que no se guardó | API: 404 «session not found or expired». UI (`lost_light_1440`): el aviso «…the feedback could not be saved for this answer» y el control deshabilitado |
| `UX-6-eval` | En modo evaluación no se acepta feedback | 403 «feedback is off in evaluation mode». Que no se emite `response_id` lo cubre el test de contrato: comprobarlo en vivo exigía una llamada pagada, porque en modo evaluación el catálogo no se sirve |
| `UX-6-ui` | Bajo cada respuesta, nunca bajo un rechazo: tres valoraciones; «Perfect» da las gracias al momento; las otras dos abren un comentario con «Send»; la valoración se bloquea tras enviar | En las 4 combinaciones: «Thanks — added as a golden-set candidate.» tras «Perfect». «Poor» abre el cuadro con contador `n/2000`. Tras «Send», el cuadro desaparece y los tres botones quedan deshabilitados. **El rechazo no se probó en el navegador** (necesita una respuesta en vivo); lo cubre `can_rate` en la suite |

## Contraste

axe-core da **0 violaciones** en `rating` y `comment`, en las cuatro combinaciones.

## Lo que se corrigió durante la UAT

1. El payload que guardaba la sesión era el `dict` sin pasar por `QueryResponse` y no coincidía con
   lo servido. Ahora se guarda ya serializado; lo cubre un test.
2. La etiqueta y el control iban en un contenedor horizontal y quedaban en los dos extremos de la
   fila a 1440 px. Ahora el control lleva su etiqueta nativa encima.

## Verificación sin coste

- Suite: **1875 verde**.
- `alembic upgrade head`: 0005 → 0006 sobre la base real.
- **La UAT dejó 15 filas** en `feedback`: ver `UX-decisions-6.md` §3.

## Veredicto

**Pasa (chat, 2026-11-06).** Casos `UX-6-*` → `ok`. Bien encontrado el payload sin serializar: lo
guardado es ahora lo servido, que era el punto de F3. Las reglas añadidas (valoración definitiva al
enviar; solo «Perfect» se puede bajar) son coherentes con F1. El rechazo sin control en el navegador
queda cubierto por `can_rate`. Decisiones del §2 y §3 de `UX-decisions-6.md` en el paso 0 del brief 7.
