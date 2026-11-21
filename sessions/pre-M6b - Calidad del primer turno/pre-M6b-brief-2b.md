# pre-M6b — Brief 2b: remates de composición

> Rama `pre-m6b-calidad`. Solo composición. **Sin coste**: se reaplica sobre lo guardado y se
> recompone el catálogo como en el brief 2. UAT con las respuestas recompuestas.

| # | Decisión | Porqué |
|---|---|---|
| E1 | **Rechazo `out_of_material`:** «I could not find this in the indexed ECSS standards.» → **«I could not find this in the passages retrieved for this question.»** | La misma afirmación sin comprobar que D5 corrigió en el encabezado |
| E2 | **Remisión duplicada:** un hueco `delegated` cuya cita ya se sirve como afirmación (mismo `[n]` y la mitad de sus palabras de contenido, la medida de D4) **no se pinta**. Sigue en `gaps` del contrato con `repeated: true` | q22: la misma remisión salía dos veces seguidas |
| E3 | **Encabezado de la remisión:** «↪️ The standard delegates this to another indexed ECSS **document**:» para cualquier destino. Sin ramificar por `document_type` | Un handbook no es un estándar; «document» es cierto en los dos casos y no necesita lookup |

Detectores del brief 1 sin cambios (P3, P5, P6 siguen a 0). Clave del catálogo sin cambio; recomponer
las 9. `pre-M6b-decisions-2b.md`, `pre-M6b-uat-2b.md` (q22 recompuesta, un rechazo, una remisión a
un handbook), docs, CHANGELOG, **un commit**.
