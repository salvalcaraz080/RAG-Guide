# pre-M6b — Brief 1: instrumento de calidad del primer turno

> Rama `pre-m6b-calidad` desde `main`. **Sin coste de LLM**: trabaja sobre los payloads ya
> guardados de las 26 candidatas del catálogo (`data/catalog/candidates_20261106T135312Z.json`) y los veredictos
> de la revisión. Contexto en `pre-M6b-resumen.md`.

## 1. Decisiones

| # | Decisión |
|---|---|
| I1 | Módulo `corpus/groundtruth/generation/quality.py` (o junto a los arneses de generación) con un **detector por patrón**, puro y con tests. Cada detector devuelve los casos con su evidencia (statement, ref, texto) |
| I2 | **P1 omisión en plantilla:** para cada cláusula citada cuyo verbatim tenga una lista (ítems `a.`, `b.`, …, o filas de tabla), contar los ítems que la respuesta cubre (cita literal o mención con su `[n]`) frente a los que tiene. Reportar la fracción por cláusula y marcar `< 1` cuando la respuesta presenta la lista como completa (sin «e.g.», «among others») |
| I3 | **P2 hueco que existe en el corpus:** para cada hueco `not_in_material`, usar el arnés `delegated → in_corpus` y el golden set (cláusulas juzgadas relevantes) para decir si había material relevante **en el corpus** y si llegó al contexto (`in_corpus_not_injected` = fallo de retrieval; `in_corpus_injected` = fallo de generación) |
| I4 | **P3 delegación a indexado:** hueco `delegated` cuyo destino es un documento indexado (misma resolución de ids que `/standards`) |
| I5 | **P5 cita colgante:** cita literal que termina en «:» (o «following», «as follows») sin que la respuesta incluya después ítems de esa cláusula |
| I6 | **P6 cita repetida:** el mismo texto citado dos veces en una viñeta o en viñetas consecutivas |
| I7 | Informe `quality report`: por patrón, nº de casos en las 26, y **concordancia con la revisión** (de los rechazos atribuidos a cada patrón, cuántos detecta; y falsos positivos en las 9 aprobadas). Un detector con falsos positivos en aprobadas se ajusta o se marca como orientativo |

## 2. Se reporta (no decide)

Línea base por patrón; para P2, el reparto retrieval / generación; lista de casos no detectables
(P4, P7) que quedan para la revisión. **Recomendación de CC** sobre el orden de los briefs 2–4 a la
vista de los números, sin implementarlos.

## 3. Cierre

`pre-M6b-decisions-1.md` con el informe; sin UAT (no hay cambio de producto). Docs, CHANGELOG,
**un commit**.
