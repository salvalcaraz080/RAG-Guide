# pre-M6b — UAT del brief 2: correcciones deterministas y redacción del hueco

**Por API**, contra el stack levantado y reiniciado con el código nuevo: `scripts/pre_m6b_uat_2.py
run`.

- **Dos respuestas del catálogo recompuesto**, sin coste: q02 y q10.
- **Tres preguntas en vivo**, el primer turno del golden set de q12, q22 y q09. Costaron **0,0096
  USD**, con un tope de 0,05.
- **Las tres mismas recompuestas desde las candidatas guardadas.** La salida en vivo varía, y estas
  muestran cada corrección sobre una respuesta conocida.

Antes de pagar la pasada:

- `scripts.catalog recompose` y `check`: clave `4abad3bb389984b9`, 9 entradas y 0 inválidas;
- `/examples`: `stale` 0 y 8 ofrecidas válidas.

**En el navegador**, con capturas de Playwright: `scripts/pre_m6b_uat_2.py screens`, en claro y a
1440 px. El front de desarrollo apuntaba a `ux_fixture_backend.py --fixtures` sobre las respuestas
guardadas por la UAT (`pre_m6b_uat_2.py fixtures`). Las capturas están en
`data/groundtruth/uat/screens/pre-m6b/brief-2/`.

Los resultados están en `data/groundtruth/generation/runs/uat_pre_m6b_2_20261114.json`. Hay un
registro por caso con `verdict = pending` (`records check`: 94 válidos). **Juzga el chat.**

## Casos

| Caso | Premisa | Qué comprobó CC |
|---|---|---|
| `M6b-2-q12-delegation` | Un `delegated` a un indexado sale en su bloque, con su cita, su `[n]` y su destino | **En vivo no salió:** esta vez el modelo no declaró la remisión a M-ST-80. Solo devolvió dos huecos `not_in_material`. Es varianza del modelo, no la composición |
| `M6b-2-q12-delegation-stored` | La q12 guardada, recompuesta | «↪️ The standard delegates this to another indexed ECSS standard:», viñeta «… — “…as specified in ECSS-M-ST-80” [1] → ECSS-M-ST-80C». `delegated_to_indexed`: M-ST-80C con `injected: true`. Captura `q12_delegation_stored` |
| `M6b-2-q22-delegation` | Lo mismo en q22 | En vivo, la remisión salió con otra cláusula: «For supplier selection ECSS-Q-ST-20 clause 5.4.1 shall apply» [7] → ECSS-Q-ST-20C, clause 5.4.1, con `injected: true`. Captura `q22_delegation_live` |
| `M6b-2-q22-delegation-stored` | La q22 guardada, recompuesta | → ECSS-Q-ST-20C, clause 5.4.2, con `injected: false`. Capturas `q22_delegation_stored` y `q22_dev_panel`: «Delegated inside the corpus to ECSS-Q-ST-20C, clause 5.4.2 (not injected)» |
| `M6b-2-q09-sublist` | Un *lead-in* citado sin sus ítems recibe los de su cláusula | **En vivo no salió:** esta vez no hubo *lead-in* colgante. Sí salió una remisión a un handbook indexado: «Reuse of existing software is address in the ECSS-Q-HB-80-01A handbook» → ECSS-Q-HB-80-01A, con `injected: true`. Captura `q09_delegation_live` |
| `M6b-2-q09-sublist-stored` | La q09 guardada, recompuesta | Bajo [15], los 4 aspectos de seguridad. Bajo [18], 8 ítems y «…and 5 more in [18]». Los ítems se pintan como verbatim; el «;» final queda fuera, como la puntuación de cierre de las citas. Capturas `q09_sublist_stored` y `q09_sublist_more_stored` |
| `M6b-2-q02-repeat` | Ya no se pinta la cita aparte que repite su afirmación; sigue en `statements` con `repeated` | `served_from: catalog`, `quotes_shown_apart` 0. La cita «The NRB shall dispose … following criteria:» tiene `repeated: true`. La viñeta acaba en «… procured software products [4].». Captura `q02_no_repeat` |
| `M6b-2-q10-repeat` | Lo mismo en q10 | La cita «It is expected to be tailored according to projects needs.» tiene `repeated: true`. El párrafo acaba en «… selected for the project [6].». Captura `q10_no_repeat` |
| `M6b-2-header` | El bloque de no encontrados dice «What I could not find in the passages retrieved for this question:» | Sale en vivo en q12, q22 y q09. Captura `header_live_q12` |
| `M6b-2-catalog` | La clave no cambia; las 9 se sirven recompuestas | La clave sigue siendo `4abad3bb389984b9`. Cambia el texto de 6 entradas (q04, q15, q11, q10, q25, q02). Las otras 3 solo ganan los campos nuevos con su valor por defecto. Citas idénticas |

## Observaciones para el juicio

- **q22: la remisión sale dos veces.** El modelo puso la misma cita delegada como afirmación del
  cuerpo («For procurement documents, ECSS-Q-ST-20 clause 5.4.2 shall apply.» [10]) y como hueco
  `delegated`. Ahora las dos se leen dentro del corpus, una debajo de la otra
  (`q22_delegation_stored`). D4 no lo cubre: es repetición entre una afirmación y un hueco, no
  entre una afirmación y su cita aparte.
- **«The standard delegates this to another indexed ECSS standard»** también encabeza una remisión
  a un handbook (q09 en vivo, Q-HB-80-01A). La frase dice «standard» por un documento que no lo es.
- **Las dos remisiones en vivo (q22 y q09) tenían su destino en contexto** (`injected: true`). Es
  el caso que ataca la regla de prompt del brief 4.

## Veredicto

**Pasa (chat, 2026-11-14).** Casos `M6b-2-*` → `ok`. Los dos casos en vivo que no reprodujeron su
patrón (q12, q09) se aceptan por varianza: las versiones recompuestas lo demuestran y los
detectores dan P3, P5 y P6 a 0 sin mover ninguna métrica de citas. Bien hecho reaplicar sobre lo
guardado en lugar de regenerar. Los tres remates del §4 de decisions van al brief 2b.
