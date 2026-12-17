# S19 · Brief 4 — Evaluación real sobre los 202, UAT y aceptación (#23–#25)

**Rama:** `s19-corpus-servido`, sobre `f2ef6ac`. Un commit, con push.
**Coste:** **una** pasada real del arnés de generación con `defaults` sobre `rag_ecss_202`. Son
51 consultas × 3 ejecuciones, los turnos previos de las multiturno y 23 casos de abstención × 3:
unas 240 llamadas y **~0,65 USD** (con la tarifa medida el 2026-11-26), más la UAT (< 0,05 USD).
Tope del brief: **1 USD**. Una segunda pasada necesita la aprobación de Salva.

## Veredicto del brief 3

- Brief 3: **ok**. G0–G4 pasan, la medición es `VALID` y la puerta está `CLOSED`.
- `a18` fuera (23 casos) y las 3 citas de `graph_targets` sin cambios: las dos aceptadas.
- **#21 (cambio de tema):** la decisión no va en S19. La reescritura de la query es una técnica
  nueva con su propia variable. Queda en la issue **#84** con los números, para medir su efecto en
  generación en este brief.
- **#19:** se cierra sin estrato `conditional`. No estaba en las cuotas y no hay hallazgo que lo
  pida.

## Objetivo

Medir la calidad de las respuestas sobre los 202 con la evaluación completa, juzgar la UAT y dejar
todo listo para que Salva acepte. **La aceptación no la registra CC.**

## Antes de pagar (comprobación sin generación)

1. **El tope diario de coste** (0,50 USD) **no puede cortar la pasada a medias.** Comprueba en el
   código si el arnés pasa por `cost_cap`. Si pasa, **para y avisa**: cambiar el tope es decisión
   de Salva. No lo subas.
2. El arnés apunta a `rag_ecss_202` y a los artefactos de 202, con la huella `6ad0d64cd2977082` en
   el golden set, en el export y en la base.
3. `LLM_EVAL_MODE=true`.
4. La pasada se lanza **en segundo plano**, con su log. Si se corta, se reanuda o se repuntúa lo
   ya guardado. No se relanza entera.

## Pasada

- `harness --runs 3 --config defaults`. Si sale con código 3 (cláusulas inyectadas sin juicio),
  **no generes otra vez**: exporta los pares, para y avisa. El chat los juzga en modo B y el
  artefacto se repuntúa sin modelo.
- `compare.py --baseline <artefacto aceptado> --baseline-config defaults --new <nuevo>`, sobre las
  29 consultas de v3, emparejadas, y sobre los casos de abstención que siguen en v3.

## Guardas preregistradas

- **G1 · Sin regresión en el CORE:** en las 29 consultas de v3, recall y precisión con una caída de
  0,05 como mucho frente a la aceptada (0,87 / 0,85), global y emparejada por consulta. Es el
  criterio de `compare.py`.
- **G2 · Integridad:** `verified` ≥ 0,98 sobre las 51, 0 rechazos con citas y 0 casos de abstención
  servidos `answered`.
- **G3 · Abstención:** tasa global ≥ 0,90 sobre los 23. Ningún caso que acertaba 3 de 3 en la
  aceptada falla ahora.
- **G4 · Sonda `table_image` (q36):** ninguna afirmación servida da un valor de derating de Table
  6-1 que no esté en una cita `verified`. Si el modelo inventa valores, es un fallo grave, aunque
  todo lo demás pase.

Si una guarda falla, no se itera: se reporta caso por caso y se para.

## Además, sin guarda (para el chat)

Métricas por estrato de las 22 consultas nuevas, con el rango entre ejecuciones, y además:
- `multi_turn_topic_change`: q49–q51 en generación (#84);
- `multi_turn`: q10, q14 y q46–q48 (#24);
- q26 (#25) y `a08` (#23), cada uno con sus 3 ejecuciones;
- latencia (mediana y p95) y coste real por turno, frente a la aceptada;
- `scripts.catalog check`: cuántas entradas del catálogo dejan de ser válidas con la clave nueva.
  **No regeneres el catálogo.**

## UAT

Por API, contra el stack levantado sobre `rag_ecss_202` (cambio temporal de `SERVED_DB`, documentado
y revertido al terminar), con capturas del render (Playwright). Las preguntas van **literales**; si
cambias una, decláralo.

1. «What thermal control coatings are used for spacecraft radiators and what are their absorptance
   and emittance?»
2. «What are the derating rules for ceramic capacitors?»
3. «How is the margin of safety of a bolted joint calculated?»
4. «Which project reviews does ECSS-E-ST-40C define for software, and what documentation is expected
   to be delivered at each of them?» (CORE, regresión)
5. La conversación de q51, sus tres turnos en la misma sesión, tal como está en el golden set.

`S19-uat-4.md` y registros con `verdict = pending`.

## Entregables

- `S19-decisions-4.md`: comprobaciones previas, guardas, tablas por estrato, `compare`, latencia,
  coste real y catálogo.
- `S19-uat-4.md`.
- La línea de `accepted.py record` lista para ejecutar, **sin ejecutarla**: la registra Salva tras el
  veredicto del chat.
- `ARCHITECTURE.md` §0 al día con lo medido. La evaluación aceptada sigue siendo la anterior hasta el
  registro.
- CHANGELOG.
- Un commit (`feat: …`), con `closes #24` y `closes #25`, y `closes #23` solo si `a08` acierta 3 de
  3. Push.

## Qué NO hacer

- No registrar `accepted.json` ni rellenar `accepted_by`.
- No cambiar el stack servido a `rag_ecss_202` de forma permanente: va después de la aceptación.
- No tocar prompt, defaults ni el tope de coste.
- No regenerar el catálogo.
