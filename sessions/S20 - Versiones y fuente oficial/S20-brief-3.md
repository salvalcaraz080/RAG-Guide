# S20 · Brief 3 — Enlace a la fuente oficial, página y figuras bajo la cita

**Rama:** `s20-versiones-fuente`, sobre `4f8a863`. Un commit, con push. **Issues:** `closes #17`
(lo que no entra se abre aparte, ver la decisión 5). **Coste:** UAT de 3 preguntas por API y render,
~0,01 USD de generación. Ningún embedding.

## Veredicto del 2c (lo transcribe este commit)

- Brief 2c: **ok**. #16 cerrada. Con esto se cumple el criterio de salida de F1 sobre la actualización
  incremental.
- G0: **la primera condición la formulé mal yo, no es un fallo del sistema**. Un chunk cambiado puede
  seguir entregándose igual, y `q31` entrega la misma cláusula en las 5 corridas. Queda solo la segunda
  condición (forma final en el plan). Seguir con el paso B fue razonable porque no tocaba la servida.
  Aun así, la regla es parar y reportar cuando una guarda falla a la letra.

## Objetivo

Que cada cita lleve al documento oficial: la página de ecss.nl de la revisión citada, la página del PDF
cuando se puede comprobar y las figuras de la cláusula bajo la cita. Sin mover la huella ni la clave de
salida.

## Decisiones cerradas

**1 · Nada de esto toca el modelo ni el corpus troceado.** Los datos nuevos viven fuera de los
artefactos que entran en la huella (`data/processed/`) y fuera del prompt y del esquema de salida del
modelo. Se añaden al componer la respuesta, después de la verificación, en un campo propio de la
respuesta (por ejemplo, metadatos de fuente por documento y cláusula citados), no dentro de `Citation`.
Si por cualquier motivo la clave de salida o la huella se mueven, para.

**2 · Enlace.** `documents.source_url` (ya cargado en el 2b), con el texto «ECSS-… on ecss.nl» y la
fecha de publicación. Se abre en pestaña nueva. Lo ve también producción, no solo dev.

**3 · Página, solo si se comprueba.** Para cada (documento, cláusula), la primera página del PDF oficial
(`data/pdf_text/`, una cadena por página, para los 202) donde aparece la **cabecera de la cláusula**, es
decir, su número y su título, normalizados igual que en la puerta de cobertura. Reglas:
- se descarta el índice y la tabla de contenidos (las páginas antes de la cláusula 1, o las que tienen
  la cabecera seguida de un número de página);
- si la cabecera aparece en más de una página tras el índice, o en ninguna, no hay página;
- una cláusula sin título (los requisitos de Q-ST-80C, §7) solo tiene página si su número aparece al
  inicio de una línea en una única página.
Se calcula en el pipeline, en un fichero lateral fuera de `data/processed/`, y se carga en una tabla
propia. Se muestra como «p. N» junto al enlace. Si falta, no se muestra nada.

**4 · Figuras bajo la cita.** Se extraen las imágenes de los `.docx`/`.doc` de las figuras registradas
(`ParsedDocument.figures`, 9.972 registros, con `export_figures` de `corpus/figures.py`) a
`data/figures/`, fuera de `data/processed/`. Los formatos que un navegador pinta (PNG, JPEG, GIF, SVG)
se sirven tal cual. EMF/WMF se convierten a PNG **solo si** hay un conversor que funcione en la imagen
Docker sin dependencias de sistema pesadas. Si no lo hay, la figura se queda en «figure not shown — see
the source», con el enlace. Endpoint de solo lectura, `GET /api/v1/figures/{fig_id}`. En la tarjeta de
la cita, debajo del verbatim, van las miniaturas de las figuras cuyo marcador `[Figure…(<fig_id>)]` está
en los chunks citados, cada una con su pie y ampliable.

**5 · Fuera de este brief:** el pie de figura que es un pie de tabla (§7, citado en #17). Arreglarlo
cambia `embed_text`, mueve la huella y exige evaluación. Abre una issue propia `watch`, que nombre la
regla de evaluación del plan.

## Medida

- **Cobertura de la página:** cláusulas citables con página, por documento y en total; separando Word y
  PDF como fuente.
- **Precisión de la página:** muestra de 40 (documento, cláusula) estratificada (CORE, handbook, fuente
  PDF, con y sin título). CC comprueba en el PDF de `data/diagnostics/s18c/pdf/`, o en el oficial, que la
  cláusula empieza en esa página. Exporta las 40 con una imagen recortada de la página para que el chat
  las juzgue.
- **Figuras:** extraídas, servibles, convertidas y no mostradas, por formato.

## UAT (por API y render con Playwright)

1. Literal: «How is the criticality category of a software item determined?»
2. Una pregunta, elegida por CC, cuya respuesta cite una cláusula con figura servible. Declara el
   criterio de elección.
3. Una pregunta, elegida por CC, que cite un documento cuya fuente es PDF.
Captura de la tarjeta de fuente en escritorio y a 390 px, comprobación axe como hasta ahora y
`verdict = pending` en `records.jsonl`. Comprueba que los enlaces abren la página correcta de ecss.nl
(HTTP 200 y que el título contiene el número del documento).

## Guardas preregistradas

- **G0 · Huella y clave:** huella `b764629d9ae89e7d`, `output_key` `9448c8a6b0a3a863`, **puerta `OPEN`**,
  `accepted.json` sin tocar.
- **G1 · Precisión de la página:** como mucho 2 errores en las 40. Con 3 o más, la página no se muestra
  (la tabla se queda, el render no) y se reporta por qué.
- **G2 · Ningún número inventado:** 0 páginas mostradas para cláusulas con ambigüedad (cabecera en 0 o
  en más de 1 página).
- **G3 · Enlaces:** los 202 `source_url` responden 200, comprobados una vez con una petición por
  documento y pausa entre peticiones; se anota la lista de los que no.
- **G4 · Producción sin dev:** en modo producción la tarjeta muestra enlace, página y figuras, y nada de
  lo que hoy es solo de dev.
- **G5 · Suite verde**, con tests de contrato para la búsqueda de página (índice, ambigüedad, sin título)
  y para el endpoint de figuras (id inexistente → 404, formato no servible → 404 con causa).

Si una guarda falla, no se itera: el porqué y se para.

## Entregables

- Código, migración, tests; `ARCHITECTURE.md` (§3 composición, §4 la tarjeta, §5 páginas y figuras,
  §0 si cambia una cifra, §7 actualizado), `RUNBOOK.md` (páginas y figuras en el pipeline y en
  `corpus.update`) y `CHANGELOG.md`.
- `S20-decisions-3.md` y `S20-uat-3.md`, con la exportación de las 40 páginas para el juicio.
