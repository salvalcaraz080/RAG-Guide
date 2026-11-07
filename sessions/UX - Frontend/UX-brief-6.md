# UX — Brief 6: feedback del usuario y candidatas al golden set

> Rama `ux-frontend`, tras el brief 5. Backend (tabla y endpoint) y frontend. Sin coste de LLM.

---

## 0. Por qué ahora

En el resumen el feedback quedaba fuera por no tener destino. Ahora lo tiene: **el golden set**
(brief 5). Una respuesta valorada «Perfect» es una **candidata**; lo demás es feedback para mejorar.
Nada entra en el golden set ni en el catálogo sin revisión del chat y de Salva.

## 1. Decisiones

| # | Decisión | Porqué |
|---|---|---|
| F1 | Bajo cada respuesta (no en rechazos ni errores), **tres opciones**: «Poor» / «Could be better» / «Perfect», como control nativo (`st.segmented_control` o `st.pills`) con el estilo de la dirección del brief 4. Una valoración por respuesta; se puede cambiar hasta que se envía el comentario | Lo pidió Salva; tres niveles bastan |
| F2 | «Poor» o «Could be better» abre un **cuadro de texto pequeño** (opcional, ≤ 2.000 caracteres) con «Send»; «Perfect» se registra al instante con un «Thanks — added as a golden-set candidate» discreto | Mínima fricción |
| F3 | **Identidad de la respuesta en el servidor:** `/query` devuelve `response_id`; la sesión guarda las últimas N respuestas completas. `POST /api/v1/feedback {session_id, response_id, rating, comment?}`: el backend busca la respuesta y **persiste el payload completo junto al feedback**. El cliente nunca envía el payload | Lo guardado es lo que se sirvió, no lo que diga el cliente |
| F4 | Tabla `feedback` en Postgres (migración Alembic): id, timestamp, session_id, response_id, `served_from`, pregunta, payload, rating, comment, `review_status` (`new` → `accepted` / `rejected`). **Sin datos del usuario** (ni IP ni identificador) | Basta para revisar; nada personal |
| F5 | Si la sesión se perdió (404), el aviso explica que el feedback no se pudo guardar para esa respuesta; no se reintenta en silencio | Mismo criterio que la sesión perdida |
| F6 | «Poor» sobre una respuesta **de catálogo** marca esa entrada para revisión (`flagged`) en el informe; no la retira sola | Señal fuerte sobre el escaparate, decisión humana |
| F7 | `scripts/feedback.py`: `list` (por estado y rating), `export` de las candidatas a un workspace de revisión con el mismo formato que el del brief 5. El chat las juzga (subagente independiente para relevancia) y decide si entran y cómo: consulta nueva del golden set con sus juicios, y además entrada de catálogo si procede | El paso de juicio no se automatiza |
| F8 | En modo evaluación no se pinta ni se acepta feedback | No contaminar arneses |

## 2. Tests

Ciclo completo por API (consulta → feedback → fila con el payload servido), `response_id` de otra
sesión o inexistente → 404, valoración sin comentario, comentario largo rechazado, catálogo `flagged`,
`export`, modo evaluación. Suite en verde.

## 3. UAT y cierre

Por API y en el navegador: las tres valoraciones, comentario, cambio de valoración, sesión perdida.
Capturas claro/oscuro 1440/390. `UX-decisions-6.md`, `UX-uat-6.md`, docs, CHANGELOG, **un commit**.
