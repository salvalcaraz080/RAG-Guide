# pre-M6b — Calidad del primer turno: resumen

> Sesión corta del proyecto, antes de M6. Nace de la revisión del catálogo (sesión UX): de 26
> primeros turnos del golden set, todos con la puerta automática en verde, una revisión
> independiente aprobó **9**. Rama `pre-m6b-calidad` desde `main` (tras el merge de `ux-frontend`).

## 1. El diagnóstico de partida

Patrones de rechazo (ids en `ARCHITECTURE.md` §7, «Calidad del primer turno»):

| # | Patrón | Capa probable | ¿Detectable sin LLM? |
|---|---|---|---|
| P1 | Respuestas de plantilla (DRD) que **omiten puntos** que están en el verbatim citado y se leen como completas (q01, q17, q18, q27) | generación | sí: ítems de lista del verbatim citado frente a lo que cubre la respuesta |
| P2 | **Fallo de retrieval servido como hueco del corpus** («I could not find in the indexed standards») (q01, q20, q24) | retrieval + redacción del hueco | parcialmente: el hueco existe en el corpus (arnés `delegated → in_corpus`) |
| P3 | **`delegated` a un estándar indexado** (q12, q22) | generación / validación | sí: el destino está en `/standards` |
| P4 | **Hueco que contradice la propia respuesta** o repite la pregunta (q05, q26, q29) | generación | difícil; juez |
| P5 | **Citas colgantes** que acaban en «:» sin su lista (q09, q25) | generación / validación | sí |
| P6 | **Citas repetidas** al final de una viñeta (q02, q10, q12, q24) | composición | sí |
| P7 | Contexto informativo mal leído (q07), cláusula fuera de contexto (q13), pregunta vecina (q16) | generación | no |

## 2. Principios de la sesión

- **Instrumento antes que técnica** (lección de pre-M6): primero detectores deterministas y
  línea base por patrón, sin generar. Lo que no se pueda detectar sin LLM se mide con la revisión.
- **Medida de cierre:** la **tasa de aprobación** de los 26 primeros turnos con el mismo protocolo
  de revisión (subagente independiente + juicio del chat). Guardas: las métricas deterministas de
  citas (recall condicional, precisión, literalidad) no empeoran por encima del ruido.
- **Una variable por brief.** Primero lo determinista y barato (P3, P5, P6: validación y
  composición), después la redacción de huecos (P2), después el prompt (P1, P4).
- **La honestidad del hueco es contrato:** «no está en el corpus» y «no lo encontré en lo que
  recuperé» son afirmaciones distintas y el producto no puede confundirlas.
- Lo que no mueva la tasa, no se adopta.

## 3. Briefs

1. **Instrumento** (hecho): detectores P1, P2, P3, P5, P6; línea base y concordancia.
2. **Deterministas** P3 (remisión dentro del corpus), P5 (sublista verbatim), P6 (sin cita
   repetida) y **redacción honesta del hueco** (P2), medidos con los detectores.
2b. **Remates de composición:** rechazo `out_of_material` honesto, remisión duplicada oculta,
   «document» en el encabezado de la remisión.
3. ~~Redacción del hueco~~ → absorbido por el 2. Lo que arreglaría q20/q24 es retrieval: fuera.
4. **Prompt** para completitud de plantillas (P1), coherencia de huecos (P4) y no remitir a lo que
   está en contexto (P3 inyectado), con pasada real y **revisión independiente: medida de la tasa**.
