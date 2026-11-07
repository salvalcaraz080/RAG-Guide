# UX — Decisiones del brief 5: catálogo de ejemplos

> **Hecho.** El catálogo es el golden set con su respuesta aprobada: **9 aprobadas de 26 y 8
> ofrecidas en 6 temas**. La pasada real costó **0,074 USD** (tope 0,50) y la UAT en vivo, 0,007
> USD. Las decisiones del chat tras la parada están en `UX-brief-5-revision.md` y aplicadas aquí
> (§3). El brief pedía `UX-decisions-4.md` y `UX-uat-4.md`, pero son las del brief 4: estas son las
> `-5`.

## 1. Cómo quedó cada decisión

| # | Implementación | Diferencia con el brief |
|---|---|---|
| K1 | Artefacto hermano `corpus/groundtruth/catalog/catalog.json`, enlazado al golden set por `query_id`. Cada entrada lleva `topic`, `area` (`software`), `catalog`, el `QueryResponse` completo, `history_answer` (el turno que guardó la sesión), `generated_at`, `approved_at`, `validity_key` e `identity` | `golden_set.json` no se toca: los arneses no cambian |
| K2 | `app/services/catalog.serve`, llamado en el router de `/query` antes de `answer_query`. Solo se recortan los espacios de los extremos. El turno entra en la sesión con `Turn.exchange`. Una sesión desconocida da 404, como en vivo | — |
| K3 | La clave es el sha256 (16 caracteres) de: `input_fingerprint`; modelo de embeddings; digest del prompt (instrucciones del modo activo y su `response_format`); `LLM_MODEL`; topes de entrada y salida; `GENERATION_GAP_KINDS`; todos los `RETRIEVAL_*` salvo `RETRIEVAL_HISTORY_QUESTIONS` (un ejemplo es siempre primer turno). Se comprueba en el `lifespan`. Una entrada que no coincide registra `catalog_entry_stale` y `GET /api/v1/examples` la cuenta en `stale`. Sin base al arrancar, nada es válido y se reintenta en la petición siguiente | Lo cuenta `/examples`, no `/health` |
| K3b | `Catalog.is_valid` es falso con `LLM_EVAL_MODE`, y el arnés llama a `answer_query` sin pasar por el router: por partida doble, nunca mide el catálogo | — |
| K4 | `served_from`, `generated_at` y (por la revisión) `generation_cost_usd` en `QueryResponse`. Al servir: `cost_usd = 0`, `usage = None` y el `latency_ms` de la petición. Insignia gris «Precomputed · 6 Nov 2026», con icono `inventory_2` y el tooltip del brief | Campo extra pedido por la revisión |
| K4b | `MIN_REVIEWED_SECONDS = 5` en `presentation.py`. El front anticipa la etiqueta con la misma regla que el backend (coincidencia exacta, primer turno). Si a los 1,5 s no hay respuesta, pasa a la etiqueta de generar. La latencia del cliente se mide **antes** del relleno | — |
| K5 | `scripts/catalog.py`: `generate` (tope 0,50 USD), `export`, `approve` y `check`. La puerta solo bloquea con `routing_filter_empty` y `table_labels_unavailable`. `export` imprime en la cabecera de cada `.md` las degradaciones que no bloquearon | `approve` añadido para importar los veredictos |
| K6 | 26 candidatas del golden set en 8 temas, en orden de preferencia. q08, q14 y q28 no encajan en ninguno y se quedan fuera (confirmado por el chat). Hay que ver §2 | **Por debajo de 16**: hay que ver §2 |
| K7 | Los temas van en `st.segmented_control` y las preguntas del tema en `st.pills`. Antes de elegir tema se ven 4: la primera de cada uno de los cuatro primeros. La página «Examples» (`/examples`) tiene buscador. Sin filtro de área. Un tema sin entradas aprobadas no se muestra. Las tarjetas de tema del brief 4 (`components/topics/`) se retiran | — |
| K8 | `GET /api/v1/examples` devuelve temas, áreas, preguntas con `valid`, `stale` y `checked`, sin respuestas. El clic va por `/query` | — |

## 2. El catálogo inicial

| Tema | Aprobadas | Ofrecidas |
|---|---|---|
| Criticality | q23 | q23 |
| Verification & ISVV | q04, q19, q15 | q04, q19 (q15 se queda como referencia: dos por tema) |
| Product assurance | q21 | q21 |
| Documentation & DRDs | q11 | q11 |
| Metrics & quality | q10, q25 | q10, q25 |
| Configuration & problems | q02 | q02 |
| Life cycle & reviews | — | tema oculto |
| Reuse & COTS | — | tema oculto |

Las 26 candidatas pasaron la puerta automática (17 `partial`). La revisión independiente rechazó 17.
Sus patrones están en `ARCHITECTURE.md` §7 («Calidad del primer turno»), con los ids. La tasa de
aprobación (9 / 26) queda como medida para una sesión de calidad de generación y retrieval. **No se
arregla aquí.**

## 3. Lo que decidió el chat en la revisión, aplicado

- **Clic en «Examples» con una conversación en curso.** Abre el diálogo «Start a new conversation
  with this example?» (Start / Cancel). Start vacía la conversación, abre «Ask» y la respuesta sale
  del catálogo. Comprobado en las cuatro combinaciones: 1 respuesta en la conversación nueva, 5,3 s y
  la etiqueta propia.
- **Diagnóstico de dev.** Muestra «Served from catalog · generation cost $0.0022», sacado de
  `generation_cost_usd`. Es un campo del contrato, porque el front no lee el artefacto.
- **`xref_over_limit` en la cabecera del `.md` de revisión** («Non-blocking degradations: …»), con
  su test.

## 4. Parado

- **Pregunta completa al pasar el ratón por una pill cortada: no hecho.** `st.pills` de Streamlit
  1.67 no tiene tooltip por opción; comprobado con Playwright: ni `title` ni `aria-label`, ni
  tooltip al pasar el ratón. Hacerlo pide CSS contra selectores internos (no se hace) o cambiar de
  widget, y eso es decisión de producto. Opciones:
  - **(a)** `st.button` por pregunta, con `help=` la pregunta. El texto se parte en líneas y no se
    corta, pero ya no es una pill.
  - **(b)** Etiqueta corta por entrada en el catálogo (`format_func`) y la pregunta completa en el
    `help` del grupo.
  - **(c)** Dejarlo así: el clic envía la pregunta entera y la respuesta la repite arriba.

  Marcado con `# TODO: pending decision in Claude Chat` en `frontend/examples_page.py`.
- **Contraste del diálogo sin medir.** Con el modal nativo abierto, axe-core cuenta 0 nodos. Se
  reporta como no medido, no como 0 violaciones.

## 5. Coste real

| Pasada | USD |
|---|---|
| `generate`: 26 candidatas | 0,0740 |
| UAT en vivo: seguimiento, segundo turno y clave alterada | 0,0072 |
| **Total** | **0,081** |
