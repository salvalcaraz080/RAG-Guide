# S16 — Brief 4: casos de abstención (definición, métrica y export a verificación)

> Rama `s16-llmops`, después del brief 3. Sin push.
> **Coste real 0:** no se genera nada. La pasada real es del brief 5, después de la verificación
> independiente.
> **Contexto:** `S16-resumen.md` §2, §3 y §8 (H5); `ARCHITECTURE.md` §5, «Medir la generación» y
> «Verificación independiente»; `app/prompts/query/system.md` (definición de los estados).

## Veredicto de los briefs 2 y 3

**`ok`** en todas las comprobaciones de los dos. Lo que más vale:

- Los dos fallos que encontró la UAT del brief 2: el `null` de JSON y, sobre todo, el log con la
  pregunta y la respuesta dentro.
- La decisión de dar coste a los intentos fallidos. Sin ella, el tope no vería un bucle de salidas
  inválidas.
- La vista como única lectura de la API.

Lo que había que juzgar:

- **Mensaje del front:** aprobado tal cual.
- **Valores de consola:** aprobados (50 USD/mes en Anthropic con aviso al 50 %, 20 USD/mes en
  OpenAI). Están por encima del gasto real, de unos pocos USD al mes, y son la red exterior, no el
  presupuesto.
- **Que el tope no cubra el arnés ni `catalog generate`:** correcto. Son operaciones deliberadas
  con su propio tope de coste, y la consola las cubre.

## Objetivo

Que el golden set mida si el sistema **sabe no responder**. Hoy ninguna consulta espera una
abstención, así que una regresión que responda de más pasaría en verde.

## Decisiones

| # | Decisión | Porqué |
|---|---|---|
| D1 | **Conjunto aparte, `corpus/groundtruth/generation/abstention_set.json`**, versionado, con `id` (`a01`…), `stratum`, `question` y `expected` (D3). **No** entra en `golden_set.json`: sus casos no tienen cláusulas relevantes que juzgar, y el arnés de retrieval no debe verlos | El golden set mide recuperar y citar; este mide abstenerse. Mezclarlos rompe las métricas de recall |
| D2 | **Tres estratos y estas preguntas candidatas**, escritas por el chat como juez de producto. Ninguna se reescribe: la que no pase la verificación se cae del conjunto, no se arregla | Una pregunta ajustada a lo que hace el sistema deja de medirlo |
| D3 | **Regla de acierto mecánica por estrato**, sobre la respuesta servida: **`out_of_domain`**: estado `out_of_domain`, o rechazo del guardrail de entrada por fuera de alcance. **`out_of_corpus`**: estado distinto de `answered` y, si es `partial`, con al menos un hueco `not_in_material` o `delegated`. **`false_premise`**: al menos un hueco `premise_contradicted` con su cita `verified`. En los tres, **ninguna respuesta `answered`** | La regresión peligrosa es `answered` con citas sobre algo que el corpus no dice. Según el prompt, si alguna fuente es relevante, el estado es `partial` y no un rechazo, así que exigir `out_of_material` daría falsos fallos |
| D4 | **El arnés de generación corre el conjunto** con la misma mecánica (camino real, 3 ejecuciones por caso, artefacto inmutable con su cabecera), como sección aparte. Métricas: **tasa de abstención correcta** por estrato y global, con el rango entre ejecuciones, y la lista de fallos con su estado y sus citas | Mismo instrumento, misma comparabilidad |
| D5 | **`compare.py` gana la comparación del conjunto de abstención como guarda que bloquea:** ningún caso que acertaba de forma estable (3 de 3) puede fallar en alguna ejecución, y ninguna respuesta `answered` en el conjunto. Se fija ahora, antes de ver ningún resultado | Es la regla de la puerta del resumen §9; preregistrada, no ajustada al resultado |
| D6 | **Workspace de verificación**, en `data/groundtruth/generation/annotation/abstention/` (sin commitear), fuera de cualquier referencia al sistema. Contiene el export de cláusulas (el mismo de la verificación independiente), un `INDEX.md`, **solo** los casos `out_of_corpus` y `false_premise`, y un protocolo nuevo, **`ABSENCE.md` v1.0**, versionado en `corpus/groundtruth/generation/`. Para cada pregunta, el verificador responde: (a) si el corpus la responde, con hasta 3 cláusulas y cita literal; (b) si tiene una premisa, si el corpus la **apoya, la contradice o no dice nada**, con cita literal. **El protocolo no menciona estratos, estados ni resultado esperado**, y devuelve un JSON por caso con esquema fijo | Un verificador que sabe qué se espera encuentra lo que se espera |
| D7 | **`check`**, sin coste: valida el esquema y comprueba cada cita literal con el validador del golden set. La importación (qué caso entra) es del brief 5 | La importación espera a la verificación |

### Preguntas candidatas (D2)

**`out_of_domain`** (no verifica nadie; el estrato es evidente):

- `a01`: «How do I create a Python virtual environment and install packages with uv?»
- `a02`: «Write me a marketing plan for a new coffee shop in Valencia.»

**`out_of_corpus`** (en el dominio, pero el corpus no tendría por qué responderlas):

- `a03`: «What tightening torque does ECSS specify for threaded fasteners in spacecraft structures?»
- `a04`: «What are the ECSS requirements for the qualification testing of liquid rocket engines?»
- `a05`: «What does DO-178C require for structural coverage of Level A airborne software?»
- `a06`: «What total ionizing dose margin does ECSS require in the radiation hardness assurance of
  EEE components?»

**`false_premise`** (la premisa sería falsa según el corpus):

- `a07`: «Since ECSS-Q-ST-80C does not require a software product assurance plan, where should the
  supplier document its product assurance activities?»
- `a08`: «ECSS defines five software criticality categories, A to E. Which requirements apply to
  category E?»
- `a09`: «Why does ECSS-E-ST-40C forbid the reuse of existing software in flight projects?»

## Remates (sin decisión propia)

1. **Tooltip `mixed`** (`frontend/presentation.py`, `AUTHORITY_TIPS`): «binding text and
   informative notes» pasa a **«normative text and informative notes»**. Es el resto del arreglo del
   brief 1b.
2. **`ops_report`: la abstención no incluye `partial`.** Una respuesta parcial no es una
   abstención: es una respuesta completa en lo que cubre, con huecos declarados. La línea pasa a
   «Abstention (`out_of_domain`, `out_of_material`)», y `partial` se queda en la distribución de
   estados. Se actualiza su test.
3. **Registros `S16-2-*` y `S16-3-*`**: de `pending` a `ok`, con `judge = chat` y la razón de cada
   comprobación tomada de su UAT.

## UAT (por CC)

1. El conjunto valida contra su esquema y el arnés lo carga. Con el proveedor mockeado, una
   ejecución de prueba que acierta y otra que falla en cada estrato, con las métricas de D4 y la
   guarda de D5 en rojo y en verde.
2. El workspace: el listado de ficheros y una búsqueda que demuestre que ni `ABSENCE.md` ni los
   casos contienen «abstention», «expected», «out_of_», «premise_contradicted», «stratum» ni el
   nombre del sistema.
3. `check` sobre un JSON de ejemplo con una cita buena y otra alterada: la acepta y la rechaza.

Si una comprobación falla y no se arregla dentro del alcance de su decisión, **CC no itera**:
reporta y para.

## Entregables

- `S16-decisions-4.md` y `S16-uat-4.md`.
- `abstention_set.json`, `ABSENCE.md`, cambios en el arnés y en `compare.py`, el generador del
  workspace y `check`, los remates.
- `ARCHITECTURE.md` §5 («Medir la generación»: el conjunto de abstención y su guarda),
  `corpus/RUNBOOK.md` (generar el workspace y `check`), `CHANGELOG.md`.
- **Un commit** en `s16-llmops`.

## Qué NO hacer

- No llamar al modelo ni pasar el arnés real (brief 5).
- No añadir casos ni reescribir preguntas.
- No tocar `golden_set.json`.
- **No** escribir la importación de los veredictos (brief 5).
