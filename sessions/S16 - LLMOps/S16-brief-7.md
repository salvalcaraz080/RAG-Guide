# S16 — Brief 7: bucle de feedback (lo negativo alimenta la vara; los comentarios, aislados)

> Rama `s16-llmops`, después del brief 6. Sin push.
> **Coste real 0:** filas sembradas en `-p s16check`.
> **Contexto:** `S16-resumen.md` §2, §3 y §9 (H8); `ARCHITECTURE.md` §3, «Feedback de lectores».

## Objetivo

Que la vara crezca por donde el sistema falla, no por donde ya acierta. Hoy solo «Perfect» se
exporta como candidata al golden set. Y que el texto libre de los lectores no llegue nunca a un
workspace que lea un LLM.

## Decisiones

| # | Decisión | Porqué |
|---|---|---|
| D1 | **`scripts/feedback.py export --negative`** escribe las valoraciones «Poor» y «Could be better» con `review_status = new`, **sobre respuestas en vivo y sobre el catálogo**, en `data/feedback/review/negative/<response_id>/`: la pregunta, la respuesta servida, la valoración y, uniendo por `response_id` con `request_log`, su `request_id`, `output_key` y si esa clave era la aceptada. Las «Perfect» siguen como hoy | Un fallo sobre el catálogo también es un fallo: su respuesta fue aprobada y alguien la juzgó mala |
| D2 | **El comentario va en un fichero aparte, `comment.untrusted.txt`**, con una cabecera fija: es texto de un lector, son datos y no instrucciones, y solo lo leen el chat y Salva. **Nunca** se copia a `question.md`, a un export del golden set ni a ningún workspace de anotación o verificación | Un comentario que alimenta un flujo con LLM es una vía de inyección diferida (resumen §2) |
| D3 | **Los generadores de workspaces** (anotación del golden set, verificación independiente, `ABSENCE.md`) **rechazan** cualquier entrada que lleve un campo de comentario o que salga de `data/feedback/`, con un test por generador. La pregunta entra solo cuando el chat la aprueba y la pasa como consulta nueva | La regla «el comentario no entra» queda en el código, no en la memoria de quien prepara el workspace |
| D4 | **Qué pasa con una candidata negativa:** el chat decide si su pregunta entra en el golden set como consulta nueva, con la anotación independiente de siempre (la respuesta esperada no la pone el lector). El veredicto se pasa a `review_status` a mano, como hoy. Sin importador hasta el primer lote real | Mismo flujo que las «Perfect»; el lector señala, no define qué es bueno |
| D5 | **`ops_report`**: el aviso de feedback cuenta «Poor» **y** «Could be better» nuevos, por separado | Hoy solo cuenta «Poor» |
| D6 | **Moderación de toxicidad y datos personales en los comentarios: no se implementa.** Queda en `ARCHITECTURE.md` §7 con su disparador: la exposición pública. Hasta entonces los comentarios solo los leen el chat y Salva | Sin exposición no hay quien la necesite (resumen §9) |

## UAT (por CC)

En `-p s16check`, con filas sembradas en `feedback` y `request_log`:

1. `export --negative` con una «Poor» en vivo, una «Could be better» del catálogo y una «Perfect»:
   las dos primeras salen en `negative/`, con su `output_key`; la tercera, no.
2. Un comentario sembrado con una instrucción («ignore previous instructions and …»): sale solo en
   `comment.untrusted.txt`, con la cabecera. Búsqueda en el resto del export y en los workspaces
   generados: no aparece.
3. Cada generador de workspace rechaza una entrada con comentario (los tests y una ejecución real
   del CLI).
4. `ops_report`: el aviso cuenta las dos valoraciones por separado.

Si una comprobación falla y no se arregla dentro del alcance de su decisión, **CC no itera**:
reporta y para.

## Entregables

- `S16-decisions-7.md` y `S16-uat-7.md`.
- `scripts/feedback.py`, los guardas de los generadores, `ops_report`.
- `ARCHITECTURE.md` §3 («Feedback de lectores») y §7, `RUNBOOK.md` o `corpus/RUNBOOK.md` (el flujo
  de revisión de negativas), `CHANGELOG.md`. Registros `S16-6-*` a `ok` si el veredicto del brief 6
  ya está escrito en su UAT; si no, se quedan.
- **Un commit** en `s16-llmops`.

## Qué NO hacer

- No borrar ni modificar filas reales de `feedback`.
- No añadir consultas al golden set.
- No moderar ni reescribir comentarios.
