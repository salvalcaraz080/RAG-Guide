# S20 · Brief 4 — Catálogo sobre los 202 (y remate de la página)

**Rama:** `s20-versiones-fuente`, sobre `7f70f61`. Un commit, con push. **Issues:** `closes #88`.
**Coste:** una pasada de `catalog generate` sobre ~26 candidatas, ~0,10 USD (tope 0,30 USD). Ningún
embedding.

## Veredicto del brief 3 (lo transcribe este commit)

- Brief 3: **ok**. G1 falló por una causa bien diagnosticada: el filtro de líneas repetidas tira los
  requisitos numerados y la regla cae en la tabla de tailoring. Parar fue lo correcto.
- He visto las hojas de la muestra: **las 30 con título son correctas**, y las 10 sin título caen todas
  en la tabla de tailoring.
- UAT: **q1 `ok`**, **q2 `ok`**, **q3 `partial`**. En q3 el enlace y el aviso «figure not shown» funcionan,
  pero la fórmula del verbatim tiene un carácter roto («GAK 󰀁»). Es un defecto previo del texto de
  origen PDF, ajeno al brief, y el lector lo ve igual. Transcríbelo a `records.jsonl`.
- Se aceptan las decisiones tomadas dentro del brief: la conversión EMF/WMF en el pipeline, el enlace
  bajo la cabecera, las imágenes como `data:` URI y `sources` en el router.

## Remates del brief 3

1. **La página se muestra solo para las cláusulas con título.** Las que no tienen título no llevan
   página. No hace falta otra muestra: la regla de las que tienen título no cambia y su muestra fue 30
   de 30. Informa de cuántas páginas se muestran.
2. **Issues `watch` nuevas, sin trabajo en S20:**
   - el índice de páginas descarta los requisitos numerados como si fueran pies de página; con eso
     arreglado, la página de las cláusulas sin título necesitaría otra muestra;
   - 4.999 figuras de documentos de origen PDF no tienen imagen; rasterizarlas desde el PDF es trabajo
     nuevo;
   - caracteres de uso privado (PUA) en el texto de documentos de origen PDF, como en E-HB-32-20 Part 6A
     §75.3.8.2. Cuenta cuántos chunks los tienen, sin arreglarlo.

## Objetivo

Que la portada vuelva a ofrecer ejemplos, y que muestren el corpus completo y no solo el software.

## Decisiones cerradas

**1 · Candidatas.** Primer turno, del golden set v4, cada una con su `query_id`:
- las 13 de las entradas actuales, regeneradas tal cual (q02, q04, q06, q07, q09, q11, q12, q15, q19,
  q21, q23, q25 y q26);
- de los dominios nuevos: q30, q31, q33, q34, q35, q37, q38, q39, q40, q41, q42, q43, q44 y q45.
- Fuera: q36, porque su valor está en una tabla imagen (#83) y la respuesta lo localiza pero no lo da.
  También fuera las multiturno.
**2 · Áreas.** El campo `area` deja de ser solo `software`. Valores: `software`, `structures`,
`thermal`, `materials`, `environment` y `project`, asignados por CC según el tema de la pregunta y
declarados en las decisions. Se mantiene «como mucho dos por tema».
**3 · Revisión a ciegas.** CC genera, pasa la puerta y exporta el workspace de revisión con las que la
pasan. El chat lo juzga con un subagente nuevo que solo ve el workspace, en tandas de hasta 8, y
después decide como juez de producto. Salva aprueba. CC importa con `approve` lo aprobado, en un
commit o en este brief si el veredicto llega a tiempo.

## Paradas

- **Tras `export`:** CC para y avisa. El veredicto vuelve en un fichero del workspace y CC importa.

## Guardas preregistradas

- **G0:** huella `b764629d9ae89e7d`, `output_key` `9448c8a6b0a3a863`, **puerta `OPEN`** y
  `accepted.json` sin tocar.
- **G1 · Coste:** ≤ 0,30 USD y una sola pasada. Una candidata que falla no se relanza: va a las
  decisions con su causa.
- **G2 · Puerta del catálogo:** se exporta solo lo que la pasa. Informa de cuántas la pasan y de la
  causa de cada una que no.
- **G3 · Al importar:** `scripts.catalog check` con 0 entradas no válidas, y al menos 10 ofrecidas que
  cubran al menos 4 áreas. Si no se llega, se reporta y no se rellena con candidatas peores.
- **G4 · Suite verde.**

## UAT

Render en producción de la portada con los ejemplos (1440 y 390 px), y una pregunta de ejemplo servida
desde el catálogo (`served_from="catalog"`, coste 0) con su tarjeta de fuente: enlace, página si la hay
y figura si la hay. `verdict = pending`.

## Entregables

`S20-decisions-4.md`, `S20-uat-4.md`, `ARCHITECTURE.md` §0 (catálogo y página mostrada) y §5 (áreas),
`CHANGELOG.md`.

## Tras la parada (2026-12-22)

**Veredicto a ciegas:** ya está en `data/catalog/review/20261222T141331Z/verdicts.json`. Lo hicieron
subagentes nuevos en tres tandas de 8 y lo ratificó el chat. Resultado: 9 `approve` (q02, q12, q19, q23,
q25, q33, q34, q41, q43) y 15 `reject`, cada uno con su motivo.
**Salva aprobó en el chat**, el 2026-12-22:
1. las 9 entradas;
2. volver a generar q06, q39 y q40 con `PYTHONIOENCODING=utf-8`, una sola vez, ~0,01 USD (dentro del
   tope de G1).

**Pasos:**
1. `approve` de las 9 y `check`.
2. Volver a generar q06, q39 y q40. Exporta las que pasen la puerta a un workspace nuevo y **para otra
   vez**: el chat las revisa a ciegas y Salva aprueba.
3. Con el segundo veredicto, `approve`, `check` y la evaluación de G3. Si no se llega a 10, se reporta y
   se publica igual con lo aprobado.
4. El UAT de la portada y el commit (`closes #88`).

**Una issue nueva (sin `watch`, milestone F2):** «La puerta del catálogo y `verified` aprueban
respuestas que un revisor rechaza: 15 de 24 en S20». Que cite los motivos de `verdicts.json` agrupados
como en el plan (atribución, núcleo como hueco, ensamblado de citas, mezcla de conceptos) y que remita a
#46.
