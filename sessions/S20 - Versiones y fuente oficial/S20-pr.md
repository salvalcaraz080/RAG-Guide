S20 — Versiones y fuente oficial (cierra F1)

## Objetivo
Cuando ECSS publique una revisión, el sistema la incorpora sin reconstruir todo, y cada cita lleva al documento oficial.

## Briefs
| Brief | Commit | Veredicto |
|---|---|---|
| 1 · Versiones: historial, caché de vectores, carga por presencia, `corpus.update` | 443c612 | ok |
| 2 · Metadatos en la servida, corrigenda, paso A y medida D1–D4 | 71d80bd | partial (parado por G2) |
| 2b · Un texto, un vector; comprobación previa | 6bc80be | ok hasta la parada |
| 2c · Paso B, igual a la servida | 4f8a863 | ok |
| 3 · Enlace a ecss.nl, página y figuras | 7f70f61 | ok |
| 4 · Página solo con título; catálogo sobre los 202 | cea1cf6 | ok |
| 5 · Portada y veredictos | 808aa29 | ok |

closes #16, closes #17, closes #88 (ya referenciadas en sus commits).

## Coste real
~0,11 USD (embeddings de Rev.1 < 0,01; UAT 0,008; catálogo ~0,10).

## Suite y puerta
Suite verde (2.529+ tests, `ruff` limpio). Huella `b764629d9ae89e7d` y `output_key` `9448c8a6b0a3a863` sin cambios: **puerta `OPEN`**, `accepted.json` sin tocar. Migraciones `0009` y `0010` aplicadas a `rag_ecss_202`.

## Consolidado
`RAG-Guide/sessions/S20 - Versiones y fuente oficial/S20-consolidado.md`
