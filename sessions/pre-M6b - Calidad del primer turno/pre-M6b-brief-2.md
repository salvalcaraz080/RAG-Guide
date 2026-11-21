# pre-M6b — Brief 2: correcciones deterministas (P3, P5, P6) y redacción honesta del hueco (P2)

> Rama `pre-m6b-calidad`. Validación y composición, **sin tocar el prompt ni el retrieval**.
> **Una pasada real ≤ 0,15 USD**: regenerar las 26 candidatas, solo si no se pueden reaplicar
> validación y composición sobre lo guardado (comprobarlo primero; si se puede, coste 0).
> Medida: los detectores del brief 1. Sin revisión independiente en este brief: la tasa se mide una
> sola vez, tras el brief 4.

## 0. Decisiones del chat sobre el brief 1

- **Orden aceptado: 2 → 4.** El brief 3 desaparece: la redacción honesta del hueco (P2) es un
  cambio de una cadena y entra aquí (D4). Lo que haría aprobables q20 y q24 es **retrieval**, fuera
  de esta sesión (queda en `ARCHITECTURE.md` §7).
- **Atribución:** q03 → P1; q06 → P4/P7; **q16 → P3 además de P7**. Actualizar `REVIEW_ATTRIBUTION`.
- **P1 orientativo, no puerta:** de acuerdo.

## 1. Decisiones

| # | Decisión | Porqué |
|---|---|---|
| D1 | **P3 — `delegated` a un documento indexado.** Decisión de producto: se sirve como **remisión dentro del corpus**, no como «otro documento». Bloque propio con su encabezado: «↪️ The standard delegates this to another indexed ECSS standard:» y la cita delegada con su `[n]` (p. ej. «For supplier selection ECSS-Q-ST-20 clause 5.4.2 shall apply.» → *ECSS-Q-ST-20C, clause 5.4.2*). Un `delegated` a un documento **no** indexado sigue con el encabezado actual. La resolución del id usa la misma que `GET /standards` | La delegación **es** el contenido normativo (q12: la respuesta central es la cita delegada). Lo falso era decir que estaba fuera |
| D2 | **Diagnóstico P3:** en `verification`, `delegated_to_indexed` con su destino y si la cláusula destino estaba **inyectada** (`injected: true/false`). Solo en el contrato y en el panel de dev | q12 tenía el destino en contexto: eso es un fallo de generación que ataca el brief 4 (regla de prompt), no algo que la composición pueda arreglar sin inventar texto |
| D3 | **P5 — cita colgante.** Una cita literal que acaba en *lead-in* («…the following:», «as follows:») sin sus ítems en la afirmación ni en la siguiente con la misma `[n]`: la composición añade **debajo**, como sublista, los ítems **verbatim** de esa cláusula que siguen al *lead-in* en el texto citado, hasta **8**; si hay más, «…and N more in [n]». Los ítems son texto del verbatim de la propia cita, no texto nuevo | Completa la cita con el texto de la norma, sin pedir nada al modelo |
| D4 | **P6 — cita repetida.** La cita mostrada aparte (`— “tramo” [n]`) **no se pinta** cuando ≥ la mitad de sus palabras ya están en su afirmación (el umbral del detector). Sigue en `statements` del contrato | Ruido puro; en las 26, P6 = «cita mostrada aparte» |
| D5 | **P2 — redacción honesta del hueco.** El encabezado de `not_in_material` pasa de «What I could not find in the indexed ECSS standards» a **«What I could not find in the passages retrieved for this question»**. El sistema no sabe en tiempo de ejecución si algo está en el corpus; sí sabe qué recuperó | El encabezado actual afirma algo que el sistema no comprueba (4 de 20 huecos sí estaban en el corpus) |

**El catálogo:** D1–D5 cambian la composición, no el prompt ni el retrieval. Comprobar si la clave
de validez cambia. Si cambia (o si cambia el texto servido), **recomponer las 9 entradas aprobadas
con la composición nueva** sin regenerarlas, si es posible desde lo guardado; si no, se reporta y el
chat decide (no se borra nada).

## 2. Medida

Detectores del brief 1 antes y después sobre las 26: P3, P5 y P6 a 0 (o con el porqué de cada
residuo); P1 y P2 sin cambio (no son de este brief). Métricas deterministas de citas sobre las 26
(recall condicional, precisión, literalidad): sin cambio más allá de lo que mueve D3 (citas añadidas
verbatim, que deben contar como literales).

## 3. UAT

Por API: q12 y q22 con el bloque de remisión dentro del corpus, q09 con la sublista y el «…and N
more», q02 y q10 sin la cita repetida, un hueco con el encabezado nuevo. Capturas del render (claro,
1440 px) de esos casos. `pre-M6b-decisions-2.md`, `pre-M6b-uat-2.md`, docs, CHANGELOG, **un commit**.

## 4. Para el brief 4 (no aquí)

Regla de prompt: *si la cláusula a la que remite una cita está entre tus fuentes, responde con ella
en lugar de remitir*. Se mide con `delegated_to_indexed.injected` de D2.
