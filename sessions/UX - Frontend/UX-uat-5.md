# UX — UAT del brief 5: catálogo de ejemplos

**Por API**, contra el stack levantado con el catálogo aprobado (clave `4abad3bb389984b9`, 9
entradas y 0 caducadas al arrancar). `scripts/ux_uat_5.py serve` y `stale`. Tres preguntas fueron
en vivo: **0,0072 USD**.

**En la UI**, con capturas de Playwright contra el backend vivo; las respuestas del catálogo no
cuestan nada. `scripts/ux_captures.py --brief 5 --live`, en claro y oscuro, a 1440 y 390 px. Las
capturas están en `data/groundtruth/uat/screens/ux/brief-5/` y se conserva una selección. Las
esperas van en `metrics.json` y el contraste en `axe.json`.

Las respuestas están en `data/groundtruth/generation/runs/uat_ux_5_20261106.json`. Hay un registro
por caso con `verdict = pending` (`records check`: 67 válidos). **Juzga el chat.**

## Casos

| Caso | Material | Premisa | Qué comprobó CC |
|---|---|---|---|
| `UX-5-catalog-first` | `first` | Una pregunta exacta del catálogo, en sesión nueva, sale del catálogo en < 1 s de servidor, con fecha y coste de generación | Pregunta: q23. `served_from: catalog`. Servidor 0,5 ms, cliente 38 ms. `cost_usd` 0. `generation_cost_usd` 0,00216. `generated_at` 2026-11-06T13:47:35Z |
| `UX-5-second-turn` | `repeat` | La misma pregunta como segundo turno va en vivo | Sesión nueva: el primer turno sale del catálogo (0,5 ms); el segundo, igual, sale `live` (14,4 s, 0,0025 USD) |
| `UX-5-follow-up` | `follow_up` | Un seguimiento tras una respuesta del catálogo va en vivo con el turno del catálogo en su historial | «And which of those measures also apply to category C software?» sale `live`, `partial`, en 18,0 s. **No nombra el estándar**, y aun así el routing lo filtró a Q-ST-80C: la pregunta del catálogo entró en la query de retrieval. La respuesta habla de «those measures» sobre la categoría C, con 6.2.2.x, 6.2.3.x y D.1 |
| `UX-5-stale` | `stale` | Con la clave cambiada, la entrada no se sirve: va en vivo, se registra y `/examples` la cuenta | Se cambió `RETRIEVAL_TOP_K=11` con un override de Compose. Se registraron 9 `catalog_entry_stale` (clave `48b1832f25410749`). `/examples` dio `stale=9` y 0 válidas, así que el front no ofrece ninguna. q02 salió `live` (15,1 s). Después se restauró: `stale=0` |
| `UX-5-wait` | capturas `waiting_*`, `precomputed_*` | En la UI, una respuesta del catálogo espera al menos 5 s con «Loading a reviewed answer», nunca la etiqueta de generar. Su línea de estado dice «Precomputed» con la fecha y sin latencia | 12 esperas medidas, de **5,18 a 5,42 s**. Etiqueta vista: solo «Loading a reviewed answer». Línea de estado: «Complete answer · Precomputed · 6 Nov 2026 · Copy», o «Partial answer · Precomputed · … · 2 aspects not found», sin cifra de latencia |
| `UX-5-empty-state` | `empty_*`, `topic_*` | El estado vacío ofrece como control segmentado los temas con respuesta aprobada, y sus preguntas como pills; un tema sin aprobadas no sale | 6 temas; faltan «Life cycle» y «Reuse». Sin tema elegido, 4 pills, más el enlace «All examples». Al elegir tema, sus preguntas |
| `UX-5-examples-page` | `examples_*`, `examples_search_*` | La página «Examples» lista las preguntas ofrecidas por tema, con buscador. Sin conversación, el clic la pregunta en «Ask» | 8 preguntas en 6 temas. «ISVV» filtra a Verification. El clic abre «Ask» y la respuesta sale del catálogo en 5,3 s. **A 390 px las pills se cortan con «…» y no muestran la pregunta completa al pasar el ratón** (ver `UX-decisions-5.md` §4) |
| `UX-5-confirm` | `confirm_*` | Durante una conversación, un clic en «Examples» pide abrir una nueva. Start la abre y el ejemplo sale del catálogo | El diálogo muestra la pregunta y «The current conversation will be closed.», con Cancel y Start. Con Start: conversación nueva con **1** respuesta, del catálogo, en 5,26–5,42 s |
| `UX-5-dev-cost` | `dev_light_1440` | El diagnóstico de dev dice «Served from catalog» con el coste de generación | «Served from catalog · generation cost $0.0022». Servidor 0,0 s, cliente 0,5 s, tokens «—» |

## Contraste

axe-core da **0 violaciones** en `empty`, `precomputed` y `examples`, en las cuatro combinaciones.
El diálogo (`confirm`) **no se pudo medir**: con el modal nativo abierto, axe cuenta 0 nodos.

## Verificación sin coste

- Suite: **1848 verde**.
- `scripts.catalog check`: 9 entradas válidas, todas consultas del golden set.

## Veredicto

**Pasa (chat, 2026-11-06).** Casos `UX-5-*` → `ok`. Esperas de 5,2–5,4 s con la etiqueta honesta,
«Precomputed» sin latencia inventada, clave caducada → en vivo y contada. El seguimiento tras una
respuesta de catálogo usa su historial, que era el riesgo de la opción. **Pills cortadas:** se
decide la opción **(a)**, botón por pregunta con el texto completo partido en líneas (brief 7).
El diálogo sin medir por axe se acepta: es el modal nativo de Streamlit.
