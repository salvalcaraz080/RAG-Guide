# S19 · Brief 5 — Signos menos en el parser (#85), re-embebido y evaluación de aceptación

**Rama:** `s19-corpus-servido`, sobre `f2ef6ac`. **Dos commits, los dos con push:** el del brief 4
(lo medido, como está) y el de este brief.
**Coste:** el re-embebido de los 202 (~0,21 USD) y **una** pasada del arnés de generación como la del
brief 4 (~0,58 USD). Más la UAT (< 0,05 USD). Tope del brief: **1 USD**. Salva aprueba las dos llamadas
de pago en el chat antes de empezar.

## Veredicto del brief 4

- **Brief 4: `ok` como medición; no se acepta.** La pasada mide un corpus con #85, y una cita que
  pierde el signo menos sale `verified`. No se acepta una evaluación sobre ese corpus.
- **Commitea el brief 4 primero, sin cambios:** `S19-decisions-4.md`, `scripts/archive/s19_uat_4.py`
  y el script de journal. Mensaje `chore: …`, sin `closes`.
- Los 2 pares sin juicio **no se juzgan**: la pasada de este brief puede traer otros.
- **G3 (0,87):** falla en tres casos de premisa falsa nuevos. Ninguno empeora respecto a la
  evaluación aceptada. Las causas son de retrieval y de generación y quedan en **#86**, sin arreglo en
  S19. En este brief G3 cambia de forma (abajo). La guarda no se relaja en silencio: el veredicto del
  4 la deja como fallo conocido.
- **«ceramic» en el título (q36):** queda en **#87**. Mueve el prompt y va en su propio brief, en S20.
- El catálogo, 13 entradas no válidas: se regenera tras la aceptación, en S20.

## Objetivo

Que el corpus de 202 conserve los guiones que el DOCX tiene como `w:noBreakHyphen`, y aceptar la
evaluación sobre ese corpus.

## Decisiones cerradas

1. **`w:noBreakHyphen` → «-» (U+002D)** en `corpus/docx_text.py`. Revisa también `w:softHyphen`: es
   un guion de partición, se omite, y si ya se omite se deja. Cuenta cuántos hay en los 171 Word.
2. **Remapeo mecánico de citas.** Las citas de golden set v4, `graph_targets` y abstención v3 que
   dejan de casar por un guion recuperado se corrigen con la misma transformación: se localiza el
   tramo en el texto nuevo, ignorando solo los guiones, y se copia literal. Se cuentan y se listan.
   **No cambia ningún juicio.** Una cita que no casa así no se remapea: se lista y se para.
3. **Pipeline completo** desde `parse_all`, con la puerta de cobertura, y re-embebido de los 202.
   Antes de escribir, copia de `data/processed/` y de `rag_ecss_202`. La base de 202 se recarga
   (`TRUNCATE` de `chunks` y carga): no es la servida y su copia está hecha.
4. **Retrieval:** el arnés sobre v4 hasta `VALID`. Si salen pares sin juicio, para y los exportas.

## Pasada de generación

La misma del brief 4: `defaults`, 3 ejecuciones, en segundo plano y con el journal. Después,
`compare.py` contra la aceptada (29 de v3) y contra `generation_20261216-172710` (las 51), sin
modelo.

## Guardas preregistradas

- **G0:** `rag_ecss` (servida) y `accepted.json` sin cambios.
- **G1 · Signos:** 0 elementos `w:noBreakHyphen` sin guion en los chunks. Las 11 ocurrencias de
  signo menos de `S19-decisions-4.md` aparecen con su signo. «Table 6-1» y los identificadores
  vuelven con guion. Fuera de lo declarado (guiones recuperados), ningún chunk cambia de texto.
- **G2 · Citas:** las 1.203 + 529 + 7 claves siguen presentes; todas las citas casan, literales o por
  el remapeo de la decisión 2.
- **G3 · CORE:** el criterio de `compare.py` frente a la aceptada, igual que G1 del brief 4.
- **G4 · Integridad:** `verified` ≥ 0,98, 0 rechazos con citas, 0 abstenciones `answered`.
- **G5 · Abstención:** ningún caso empeora frente a `generation_20261216-172710`. Los 20 que
  acertaban siguen 3 de 3; a21, a22 y a26 son el fallo conocido de #86. Tasa global ≥ 0,87.
- **G6 · q36:** ningún valor de derating sin cita `verified`.

Si una guarda falla: no se itera, se reporta y se para.

## UAT

La del brief 4, literal (`s19_uat_4.py`), contra el stack sobre `rag_ecss_202` (cambio temporal,
revertido al terminar), con capturas. `S19-uat-5.md` y registros `pending`.

## Entregables

- `S19-decisions-5.md`: recuento de `noBreakHyphen` y `softHyphen`, lista de citas remapeadas,
  guardas, tablas como las del brief 4 (las 51 y por estrato), `compare` doble, coste real.
- `S19-uat-5.md`.
- La línea de `accepted.py record` lista, **sin ejecutar**.
- `ARCHITECTURE.md` §0 con lo medido y la puerta `CLOSED` hasta el registro. CHANGELOG.
- Un commit (`fix: …`, `closes #85`), y además `closes #23`, `closes #24` y `closes #25`, que ya se
  midieron en el brief 4. Push.

## Qué NO hacer

- No registrar `accepted.json`.
- No tocar el prompt, los defaults ni el catálogo.
- No arreglar #86 ni #87.
- No dejar la pila servida sobre `rag_ecss_202`.
