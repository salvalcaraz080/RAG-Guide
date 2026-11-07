# UX — Decisiones del brief 6: feedback del usuario

> **Hecho, sin coste de LLM.** La UAT valoró respuestas del catálogo. Una decisión queda parada:
> borrar las filas que dejó la UAT (§3).

## 1. Cómo quedó cada decisión

| # | Implementación | Diferencia con el brief |
|---|---|---|
| F1 | `st.segmented_control` «Rate this answer» bajo el bloque de respuesta, con su etiqueta nativa encima. Solo en `answered` y `partial` con `response_id`: nunca en un rechazo ni en un error. Se puede cambiar hasta enviar un comentario | — |
| F2 | «Perfect» se envía al momento, con «Thanks — added as a golden-set candidate.». «Poor» y «Could be better» abren un `st.text_area` opcional (`max_chars=2000`) con «Send»; enviado, «Thanks — your feedback was sent.» y el control deshabilitado | — |
| F3 | `issue_response_id` en el router de `/query`, después del catálogo o de `answer_query`. La sesión guarda el payload **ya serializado por `QueryResponse`**: lo que recibió el cliente, campo por campo. Guarda las últimas 20 (`MAX_KEPT_RESPONSES`, constante, sin variable de entorno): más que la ventana del historial (10), porque se puede valorar una respuesta que sigue en pantalla. Sin sesión no hay `response_id` | N = 20 |
| F4 | Tabla `feedback`, migración `0006`. Clave primaria `response_id`: una fila por respuesta, y la segunda valoración la reemplaza (upsert). Columnas: `session_id`, `served_from`, `question`, `payload` JSONB, `rating`, `comment`, `flagged`, `review_status` (`new`) y `created_at` / `updated_at`. Índice por (`review_status`, `rating`). Nada del lector | `updated_at` y `flagged` como columnas |
| F5 | 404 con sesión perdida o con un `response_id` que esa sesión no sirvió. La UI dice «The server no longer holds this conversation, so the feedback could not be saved for this answer.» y cierra el control. No hay reintento | — |
| F6 | `flagged = served_from == "catalog" and rating == "poor"` al guardar. `scripts/feedback.py list` lo marca. No retira la entrada | — |
| F7 | `list [--status] [--rating]`; `export` de las «Perfect» con estado `new` a `data/feedback/review/<ts>/`, en el formato del catálogo (cabecera, respuesta y verbatim de cada cláusula citada) con `verdicts.json` (`verdict` `accepted` / `rejected`, `catalog`, `notes`). Comprobado contra Postgres | No hay comando para importar veredictos: el brief no lo pide |
| F8 | En modo evaluación no hay `response_id` (nada que pintar) y `/feedback` responde 403 | — |

**Reglas que añadí:**

- Una valoración `poor` o `could_be_better` es **definitiva**: otra sobre la misma respuesta da
  409. «Perfect» es la única que se puede cambiar, y solo con comentario.
- Un clic sobre la opción ya elegida no la quita: se restaura, porque una valoración se cambia, no
  se retira.

## 2. Para el chat

- **Una «Perfect» sobre una respuesta del catálogo** se exporta como candidata, aunque su pregunta
  ya está en el golden set. El `.md` dice `served from: catalog`. Si conviene excluirlas de
  `export`, es un cambio de una línea.
- **Sin importador de veredictos.** `review_status` pasa a `accepted` / `rejected` a mano hasta que
  haya un primer lote real.
- **El comentario se guarda tal cual,** sin moderación: puede contener cualquier cosa que escriba
  el lector, y solo lo leen el chat y Salva.

## 3. Parado

- **15 filas de la UAT en `feedback`** (todas de esta sesión, `review_status = new`): 12 de las
  capturas, 2 de la UAT por API y 1 de la prueba de `export`. Contaminarían la primera revisión
  real. Borrar datos es una parada obligatoria. Con el visto bueno:
  `DELETE FROM feedback WHERE created_at::date = '2026-11-06'`, o marcarlas `rejected`.
