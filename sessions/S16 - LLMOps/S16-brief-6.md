# S16 — Brief 6: puerta de evaluación por evidencia (CI y arranque)

> Rama `s16-llmops`, después del brief 5. Sin push (el remoto del CI se prueba en diciembre).
> **Coste real 0.**
> **Contexto:** `S16-resumen.md` §4 y §9 (H7); `S16-decisions-5.md` (D4, D5, D6).

## Veredicto del brief 5

**`ok`** en las cinco comprobaciones. Las dos desviaciones son correctas: medir el golden set v3
(el brief se equivocaba al decir v2) y comparar con las dos referencias porque los documentos
discrepaban. El coste (0,31 USD) es una sola pasada y se explica por la v3.

**Juicios pendientes:**

- **Línea base aceptada.** Ninguna métrica global ni media emparejada empeora más de 0,05, y lo que
  se mueve por consulta queda dentro del ruido por estrato (N = 3, rango hasta 0,47). La precisión
  de `multi_turn` (q10, q14) y q26 se vigila en las próximas pasadas, sin acción ahora.
- **`a08`: la regla se queda como está, y es un fallo real, no un exceso de rigor.** La respuesta
  dice en el texto que las categorías son A–D, pero el bloque de huecos dice «no encontré los
  requisitos de la categoría E». Quien lea solo ese bloque entiende que la categoría E podría
  existir. Es poco frecuente (1 de 27 ejecuciones de abstención), así que **no se toca el prompt
  en S16**. Queda como debilidad conocida, con disparador: que se repita en la próxima pasada o en
  tráfico real.
- **Citas fuera de su afirmación:** el criterio «deben bajar» cuenta en absoluto y castiga el
  volumen; la tasa es la misma (4,1 % frente a 4,3 %). Se corrige en D5 de este brief.

## Objetivo

Que un cambio que puede mover la salida **no llegue a `main` sin una evaluación aceptada que lo
cubra**, y que un despliegue cuya configuración no coincide con la evaluada **se vea**. CI no tiene
claves, ni `data/processed/`, ni minutos para una pasada real: la puerta comprueba la evidencia,
no la produce.

## Decisiones

| # | Decisión | Porqué |
|---|---|---|
| D1 | **`accepted.py gate`**, sin base, sin red y sin `.env`: recalcula desde el repo los componentes de la identidad que dependen del código (digest del prompt y del esquema, y los defaults de `Settings` que entran en la clave: `RETRIEVAL_*`, `LLM_MODEL`, `MAX_*`, `GENERATION_GAP_KINDS`) y los compara con `accepted.json`. La huella del corpus y el modelo de embeddings, que CI no puede calcular, se comparan con los que declara `golden_set.json` (versionado). Si algo difiere, sale con 1 y **lista los componentes que cambiaron** y los comandos para cerrar la puerta (pasada del arnés, `compare.py` contra el artefacto aceptado, `accepted.py record`) | Es la regla del resumen §9: el disparador es la huella de lo que mueve la salida, no cada commit |
| D2 | **`accepted_by` vacío cuenta como no aceptado:** `gate` falla. Este brief lo rellena para la línea base actual con `chat: S16 brief 5 verdict, 2026-11-26` | Una evaluación registrada no es una evaluación aceptada |
| D3 | **En CI, como un paso del job de tests**, no un job nuevo: tarda segundos, y cada job arranca una máquina que gasta minutos | Minutos de la cuenta |
| D4 | **En el arranque de la API:** si la clave de salida calculada con la configuración real (`.env` incluido) no es la de `accepted.json`, se registra `output_identity_not_accepted` (warning) con los componentes que difieren. No bloquea. Y `ops_report` añade un aviso si alguna fila del periodo tiene un `output_key` distinto del aceptado | CI solo ve los defaults; una variable de entorno puede cambiar la salida en el despliegue sin pasar por CI |
| D5 | **`compare.py`: citas fuera de su afirmación por tasa, no por recuento.** Bloquea si la tasa nueva supera a la de la referencia en más de **1 punto** (absoluto). Las comparaciones del brief 5 se vuelven a ejecutar con el criterio nuevo y se informa del resultado, sin cambiar nada más | El criterio actual da rojo con la misma tasa en cuanto hay más citas |
| D6 | **Documentado como flujo:** `ARCHITECTURE.md` §5 y `corpus/RUNBOOK.md`, «Cambiar algo que mueve la salida»: qué cuenta como cambio de identidad, la pasada, la comparación contra el aceptado, quién acepta (el chat, por escrito en su veredicto) y `record`. `CLAUDE.md` gana una línea: un brief que cambie la identidad declara su pasada y su coste | Es el cuarto lector del art. 2 de S15: quien mantiene la calidad |

## UAT (por CC)

En un clon limpio, sin `.env` ni `data/processed/`, como en S15:

1. `gate` en verde sobre `s16-llmops`.
2. **Rojo por componente**, cada uno en una rama temporal local que se borra al terminar: una
   palabra del prompt de sistema; `RETRIEVAL_TOP_K` por defecto; `LLM_MODEL` por defecto. Cada uno
   sale con 1 y nombra exactamente su componente.
3. `accepted_by` vacío: rojo.
4. El paso de CI ejecutado en local con los mismos comandos del workflow (el remoto, en diciembre).
5. **Arranque:** en `-p s16check`, con `RETRIEVAL_TOP_K=12` en el entorno, aparece
   `output_identity_not_accepted` con ese componente; sin él, no aparece. `ops_report` con una fila
   sembrada de otra clave: el aviso aparece.
6. **D5:** las dos comparaciones del brief 5 con el criterio nuevo (sin pasada nueva).

Si una comprobación falla y no se arregla dentro del alcance de su decisión, **CC no itera**:
reporta y para.

## Entregables

- `S16-decisions-6.md` y `S16-uat-6.md`.
- `accepted.py gate`, `accepted.json` con `accepted_by`, el paso en `.github/workflows/ci.yml`, el
  aviso de arranque, el aviso de `ops_report`, el criterio de `compare.py`.
- `ARCHITECTURE.md` §5 y §6 (CI), `corpus/RUNBOOK.md`, `RUNBOOK.md` (el aviso de arranque),
  `CLAUDE.md`, `CHANGELOG.md`. Registros `S16-5-*` a `ok`.
- **Un commit** en `s16-llmops`, sin push.

## Qué NO hacer

- No llamar al modelo ni meter una pasada real en CI.
- No tocar el prompt por `a08`.
- No bloquear el arranque por la identidad.
