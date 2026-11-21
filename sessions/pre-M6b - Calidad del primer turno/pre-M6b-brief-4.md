# pre-M6b — Brief 4: reglas de prompt para completitud, coherencia de huecos y remisiones

> Rama `pre-m6b-calidad`, tras el brief 2b. **Una variable: la revisión del prompt** (tres reglas,
> medidas juntas por la tasa). **Una pasada real ≤ 0,50 USD**: regenerar las 26 candidatas y una
> pasada del arnés de generación para las guardas. **Tiene una parada**: la revisión independiente.

## 0. Remate del brief 2b (front, no mide)

La insignia del rechazo `out_of_material` pasa de «Not in the standards» a **«Not found»**, con el
tooltip «Nothing relevant in the passages retrieved for this question.». Misma corrección que E1.
Va en el commit de este brief; no afecta a la medida.

## 1. Las reglas

| # | Regla (en el system prompt, redactada por CC en el estilo del prompt actual) | Patrón |
|---|---|---|
| G1 | Cuando la pregunta pide **qué debe contener** un documento, plan o plantilla, o la cláusula citada es una **lista o tabla de elementos requeridos**: enumera **todos** sus elementos. Si son demasiados para la respuesta, dilo explícitamente («the template defines N items; the main ones are…») en vez de presentar una selección como completa | P1 |
| G2 | Un hueco solo puede declarar un aspecto que **ninguna afirmación de la respuesta cubre**. No conviertas la pregunta en hueco; si cubres parte de un aspecto, el hueco nombra solo la parte que falta | P4 |
| G3 | Si la cláusula a la que remite una de tus fuentes **está entre tus fuentes**, responde con ella y cítala en lugar de declarar la remisión | P3 inyectado |

Nada más en el prompt. Si al redactarlas CC ve que alguna choca con una regla existente, lo reporta
en decisions y elige la redacción mínima que no la contradiga.

## 2. Medida y guardas (preregistradas)

- **Medida principal: tasa de aprobación** de las 26 con el protocolo de la sesión de UX (subagente
  independiente con solo el workspace + juicio del chat). Línea base **9/26**.
- **Criterio de adopción:** ≥ **12/26** (+3) y que se cumplan las guardas. Una sola ejecución: con
  esa varianza, +3 es el mínimo que se lee como señal. Si no se alcanza, no se itera: se reporta por
  caso y para.
- **Guardas (arnés de generación, una pasada de la variante frente a la última línea base de
  defaults):** recall de citas condicionado y precisión **no bajan más de 0,03** (el suelo de ruido
  global medido); literalidad sin regresión; `needs_review` sin aumento.
- **Detectores del brief 1 sobre las 26 nuevas** (se reportan, no deciden): P1 (cobertura por
  cláusula), P3, P5, P6, y `delegated_to_indexed.injected` → debería tender a 0.

## 3. Pasos

1. Reglas en el prompt; tests de prompt actualizados.
2. **El cambio de prompt cambia la clave del catálogo:** las 9 entradas quedarán caducadas y el
   escaparate vacío hasta el paso 5. Es esperado; no se toca nada a mano.
3. Pasada: `catalog.py generate` sobre las 26 (las mismas candidatas) y una pasada del arnés de
   generación. Coste real reportado.
4. `export` del workspace de revisión. **Parada: el chat revisa** y devuelve `verdicts.json`.
5. Con los veredictos: medir la tasa, aplicar el criterio. **Si se adopta**, `approve` importa las
   aprobadas al catálogo con la clave nueva. **Si no**, revertir el prompt (el catálogo vuelve a ser
   válido con la clave anterior) y reportar.

## 4. Cierre

`pre-M6b-decisions-4.md` (tasa, guardas, detectores, por caso), `pre-M6b-uat-4.md` (por API: dos
respuestas del catálogo nuevo y una en vivo de plantilla DRD; captura de una), docs, CHANGELOG,
**un commit**.
