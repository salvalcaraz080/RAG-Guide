# S18 · Brief 2 — DESCARTADO, no ejecutar

La premisa era falsa. El brief leyó `requirements_with_id`, que solo cuenta los requisitos con UID de
DOORS, como el total de requisitos. Los estándares sí tienen requisitos (141 de 143), solo que sin UID.
Lo midió CC antes de implementar y paró: no hay cambios ni commit. Lo que sí falta, la letra de
requisito (`5.2.1a`) en la cita, queda como `watch` en **#77**, con su gatillo. Ninguna medición lo pide
hoy. Los dos estándares sin requisitos (S-ST-00-01C, glosario, y Q-ST-60-13C) se revisan en el brief 3.

---

*Texto original, conservado por trazabilidad:*

# S18 · Brief 2 — Requisitos sin estilo `require:*`

**Rama:** `s18-corpus-completo`, sobre `a9f1d2a`. Un commit, con push. **Coste LLM declarado: 0 USD.**
Sin red. **Issues:** avanza #14 (generalización del parser); no la cierra.

## El hallazgo

El diagnóstico del brief 1 (`S18-decisions-1.md` §4) da **0 requisitos** en los 66 estándares que vienen
de `.doc` y en 29 de los 77 `.docx`: 95 de 143 estándares y adopciones con Word. Pasa también en el corpus
vivo: E-ST-70-01C, E-ST-70-31C, E-ST-10-06C, M-ST-10C, M-ST-40C, M-ST-80C y Q-ST-30-02C solo tienen
chunks de sección. Como el parser reconoce los requisitos por el estilo de Word `require:level*`
(`corpus/parser.py`), un documento que marque sus requisitos de otra forma pierde la granularidad de
requisito sin que nada falle. Es una pérdida silenciosa, y en dos de cada tres estándares.

**Objetivo:** que todo estándar cuyos requisitos sean reconocibles en el fuente salga con unidades de
requisito citables, sin cambiar nada en los documentos que ya los tienen.

## Decisiones cerradas

- **Identidad de un requisito sin ID de DOORS:** la cláusula más la letra del requisito, que es como
  ECSS los cita (`5.2.1a`). `requirement_uid` queda vacío; no se inventa ningún UID. Si ya hay
  documentos con ID, la cita se construye para los nuevos igual que para esos (misma forma de
  `clause` y de `anchor`), sin ningún formato aparte.
- **El reconocimiento se basa en la estructura, nunca en «shall».** Se usa un estilo, la numeración de
  lista o un marcador literal `a.`/`b.` dentro de una cláusula de requisitos. Detectar por la palabra
  «shall» inventaría requisitos en notas y handbooks.
- **Los handbooks no entran** en este brief: son informativos y en ECSS no llevan requisitos.

## Tarea 1 — Diagnóstico del marcado (antes de tocar el parser)

Con `corpus/diagnostics/audit_structural_styles.py`, o una extensión suya, sobre `data/diagnostics/s18/
parse_ready/`: para los 95 estándares sin requisitos, cómo se marcan los requisitos en el fuente
(estilo, numeración de lista de Word, marcador literal) y cuántos documentos sigue cada patrón.
Se compara con un documento que sí funciona (E-ST-40C Rev.1).

**Parada preregistrada (P1):** si en más de 10 de los 95 no hay ningún patrón estructural reconocible,
CC no implementa la Tarea 2 para esos documentos. Los lista con un ejemplo de párrafo y sigue con el
resto.

## Tarea 2 — Reconocimiento generalizado

Se amplía el parser con los patrones que la Tarea 1 encuentre, uno por familia, con un test cada uno
(fixture DOCX mínima, sin `data/`). Se reutiliza la maquinaria actual: `flush_requirement`, las
continuaciones y los niveles. No se crea un segundo camino.

## Tarea 3 — Medición

Se rehace la pasada de diagnóstico (`corpus.diagnostics.full_pass --out data/diagnostics/s18b`) y se
compara con `s18`.

## Guardas preregistradas

- **G1 · Contrato intacto:** `corpus/manifest.yaml`, `data/processed/`, la base y la
  `input_fingerprint` `ab3fce8b5cb1a0d4` siguen sin cambios. Todo va bajo `--out`.
- **G2 · Sin regresión donde ya funcionaba:** los 48 documentos que en `s18` tenían requisitos con ID
  producen exactamente los mismos chunks (hash por chunk). Si cambia uno solo, se para.
- **G3 · Sin requisitos inventados:** en ningún handbook aparece un requisito, y en ninguna cláusula de
  definiciones, de referencias normativas ni de notas. Se comprueba sobre toda la pasada.
- **G4 · Muestra revisable:** para 5 estándares de familias distintas (al menos uno de los 7 vivos),
  se compara el número de requisitos extraídos con un recuento manual sobre el fuente en dos
  cláusulas por documento. La tabla va en decisions con el recuento y el extraído. **Si alguna
  diferencia pasa del 10 %, se para.**

## Entregables

- `S18-decisions-2.md`: patrones encontrados, con el número de documentos de cada uno; documentos que
  quedan sin requisitos y por qué; antes y después por documento (requisitos, chunks, tokens);
  resultado de cada guarda; cuántos de los 7 vivos cambian. Esto último anticipa el diff del
  re-embebido de S19.
- Sin UAT: el producto servido no cambia.
- `CHANGELOG.md`; `ARCHITECTURE.md` §5 si describe el reconocimiento de requisitos. La §0 no cambia:
  el corpus vivo es el mismo.
- Un commit (`feat: …`, `refs #14`), push de la rama.

## Qué NO hacer

- No promover nada a `data/processed/` ni embeber.
- No tocar el troceo de tablas ni el tope de 512 tokens: van en un brief aparte, con el re-embebido.
- No reparar las secciones vacías, la numeración ni E-HB-10-12A: esas van en el brief 3.
