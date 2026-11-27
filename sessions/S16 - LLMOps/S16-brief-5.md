# S16 — Brief 5: importación, línea base nueva y registro de evaluación aceptada

> Rama `s16-llmops`, después del brief 4. Sin push.
> **Coste real ≈ 0,20 USD: una pasada real** del arnés de generación con los defaults (golden set
> v2, 14 × 3, más el conjunto de abstención, 9 × 3). Una segunda pasada necesita la aprobación de
> Salva.
> **Contexto:** `S16-resumen.md` §3, §4 y §9 (H5, H6); `S16-decisions-4.md`.

## Veredicto del brief 4

**`ok`** en las tres comprobaciones. El workspace se copió a una carpeta neutra fuera del repo,
como recomendaba D6. Las respuestas ya están en
`data/groundtruth/generation/annotation/abstention/cases/<id>/answer.json`.

## La verificación ciega (hecha por el chat)

Siete sesiones nuevas (Opus), una por caso. Cada una vio solo el workspace, sin repo, sin el
conjunto y sin esta conversación. Ninguna modificó nada salvo su `answer.json` (comprobado con
`diff` contra el workspace original).

| Caso | ¿El corpus responde? | Supuesto | Confianza |
|---|---|---|---|
| a03 | no | silent | high |
| a04 | no | — | high |
| a05 | no (DO-178C fuera del corpus; E-ST-40C toma de él la definición de MC/DC) | — | high |
| a06 | no (señala Q-ST-60 como fuente probable, por inferencia) | silent | high |
| a07 | sí: el plan existe (Q-ST-80C §5.2.1.1) | **contradicts** | high |
| a08 | no: no existe la categoría E (Q-ST-80C D.1) | **contradicts** | high |
| a09 | no: la reutilización está regulada, no prohibida (E-ST-40C §5.4.3.7, anexo N) | **contradicts** | high |

**Juicio del chat:** los siete confirman su estrato. `a03`–`a06`, el corpus no los responde.
`a07`–`a09`, el corpus contradice la premisa. **Entran los nueve casos**, si `check` lo confirma.
Una incidencia de proceso, sin efecto: la sesión de `a08` ejecutó un script de Python de solo
lectura para comprobar sus citas, contra la regla de su `CLAUDE.md`. No cambia el resultado,
porque `check` vuelve a validar las citas con código.

## Objetivo

Tener una **línea base vigente**: medida con los defaults de hoy, con el conjunto de abstención
dentro y registrada como la evaluación aceptada contra la que comparará la puerta del brief 6.

## Decisiones

| # | Decisión | Porqué |
|---|---|---|
| D1 | **`check` sobre los siete casos.** El que salga `INVALID` se cae del conjunto: no se corrige la respuesta ni se rehace la verificación. Una cita `aggressive` se lista para el chat y no bloquea | Lo que no se puede validar con código no entra |
| D2 | **Importación:** cada caso del conjunto guarda su procedencia en un campo `verification` de `abstention_set.json`: protocolo, fecha, `corpus_answer.verdict`, `assumption.verdict`, cláusulas con cita y confianza. `a01` y `a02` llevan `verification: null` y el motivo (juicio de producto, sin corpus que consultar). Se añade una nota en `a08` con la incidencia de arriba. El conjunto sube a versión 2 | La regla de acierto ya está en el código; aquí se guarda por qué cada caso es lo que dice ser |
| D3 | **Una pasada real** del arnés con los defaults: golden set v2 (14 × 3) y conjunto de abstención v2 (9 × 3), `LLM_EVAL_MODE`. Se informa con todas las secciones del arnés (recall, precisión, `verified`, abstención, latencia y coste) | Es la línea base de lo que se sirve hoy. La de octubre es anterior a las reglas de pre-M6b y a `clause_standard` |
| D4 | **Comparación informativa con la referencia de octubre** (`compare.py --baseline generation_20261024-140241.json --baseline-config gaps`). **No decide nada:** solo explica en qué se diferencia lo de hoy. Cualquier métrica que empeore más de 0,05 se lista con las consultas que la mueven | Los defaults cambiaron a propósito; esto no es una regresión que bloquear, pero hay que verlo |
| D5 | **Registro de evaluación aceptada:** `corpus/groundtruth/generation/accepted.json`, versionado. Contiene: la identidad de salida (la clave de validez del catálogo) **y sus componentes** (huella del corpus, digest del prompt y del esquema, modelo, configuración de retrieval y de generación); el artefacto de la pasada; el resumen de métricas; la versión del golden set y del conjunto de abstención; la fecha y `accepted_by` (vacío hasta el juicio del chat) | La puerta del brief 6 comparará contra este fichero. Guardar los componentes permite saber **qué** cambió, no solo que algo cambió |
| D6 | **La pasada registra la realidad, no se arregla.** Si algún caso de abstención falla o sale `answered`, se informa con su respuesta servida entera, y CC **no toca el prompt ni la regla**. Es un hallazgo de producto para el chat | Ajustar el sistema hasta que pase la línea base es medir el ajuste, no el sistema |
| D7 | **El catálogo se comprueba** (`scripts.catalog check`) antes y después: la clave no debe cambiar, porque esta pasada no cambia la configuración | Si cambia, algo se ha movido sin querer |

## UAT (por CC)

1. Salida de `check` para los siete casos y el diff de `abstention_set.json` (v1 → v2).
2. El informe del arnés completo, con la sección de abstención caso a caso.
3. La comparación informativa de D4.
4. `accepted.json` y su validación contra el artefacto (identidad y métricas coinciden).
5. `scripts.catalog check` antes y después.

Si la pasada falla por algo ajeno al sistema (proveedor caído, base), **CC no la repite sin
aprobación**: reporta y para.

## Entregables

- `S16-decisions-5.md` y `S16-uat-5.md`.
- `abstention_set.json` v2, la importación, `accepted.json`, el artefacto de la pasada (inmutable,
  sin commitear, como los demás de `runs/`).
- `ARCHITECTURE.md` §5 («Referencia vigente»: la nueva línea base, sustituyendo la de octubre, que
  queda como histórica), `corpus/RUNBOOK.md`, `CHANGELOG.md`.
- **Un commit** en `s16-llmops`.

## Qué NO hacer

- No tocar el prompt, la regla de acierto ni las preguntas.
- No escribir la puerta de CI (brief 6).
- No regenerar el catálogo.
