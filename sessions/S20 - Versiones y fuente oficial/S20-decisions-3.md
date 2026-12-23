# S20 · Decisions — Brief 3: enlace a la fuente oficial, página y figuras bajo la cita

**Rama:** `s20-versiones-fuente`, sobre `4f8a863`. **Cierra** #17. **Coste real:** 0,0076 USD (las 3 respuestas
del UAT; ningún embedding). **Parado:** la guarda **G1 falló** (10 errores en las 40 páginas, el límite era 2), y
por su propio texto la página del PDF **no se muestra**; el resto del brief se hizo. Nada irreversible.

## Veredicto del 2c, transcrito

Brief 2c ok, #16 cerrada, y con ella el criterio de salida de F1 sobre la actualización incremental. G0 del 2c:
la primera condición estaba mal formulada, no era un fallo del sistema; vale la segunda. La regla de parar y
reportar cuando una guarda falla a la letra sigue en pie, y es la que aplico a G1 (ver abajo).

## Guardas preregistradas

| Guarda | Resultado | Medida |
|---|---|---|
| **G0** · huella y clave | **cumple** | Huella `b764629d9ae89e7d`, `output_key` `9448c8a6b0a3a863`, puerta `OPEN`, `accepted.json` sin tocar. `data/processed/` byte a byte igual a `data/processed.s20-pre/` (`chunks.json` y `embeddings.npy` con el mismo SHA-256). `init` con la imagen nueva: `corpus_already_loaded`, 69.158 chunks, 0 cambios. |
| **G1** · precisión de la página | **FALLA** | 40 pares (documento, cláusula): **30 con título, 30 aciertos; 10 sin título, 10 fallos**. Ver «Por qué falla G1». Consecuencia de la guarda: la tabla se queda y el render no muestra la página. |
| **G2** · ningún número inventado | **cumple** | La tabla solo guarda cláusulas con la cabecera en exactamente una página (274 ambiguas y 2.162 sin cabecera quedan fuera) y el render no pinta ninguna (`PAGE_SHOWN = False`); lo prueba un test. |
| **G3** · enlaces | **cumple** | Los 202 `source_url` respondieron 200, con una petición por documento y 1,5 s de pausa, y los 202 títulos de página llevan el número del documento (`data/diagnostics/s20c/links.json`). Ninguno falla. |
| **G4** · producción sin dev | **cumple, salvo la página** | Con `FRONTEND_ENV=production`, todas las tarjetas citadas llevan el enlace con su fecha (9 de 9, 3 de 3, 1 de 1) y las figuras; 0 nodos solo de dev (`.added`, `.diag`, `.uncited`). La página no se muestra por G1. |
| **G5** · suite verde | **cumple** | 2.526 tests pasan (antes 2.465), 8 `real_llm` deseleccionados, `ruff check .` limpio. Contrato de la búsqueda de página (índice, ambigüedad, sin título, título partido), del endpoint (id inexistente → 404; formato no servible → 404 con la causa; ruta fuera de la carpeta → 404) y del render (producción = desarrollo). |

## Por qué falla G1 (el porqué de cada caso, sin iterar)

La regla de la decisión 3 para una cláusula **sin título** (número al inicio de una línea en una única página)
solo se aplica en Q-ST-80C: los requisitos del §7 son los únicos citables sin título (222 cláusulas; 80 con
«página»). **La causa, comprobada:** en el PDF cada requisito abre su línea con el número y un punto
(«5.1.2.1 .»), pero el índice de páginas descarta las líneas que se repiten en ≥ 40 % de las páginas con los
dígitos enmascarados (la regla de las cabeceras y pies repetidos de la puerta de cobertura), y «#.#.#.# .» se repite en
casi todas: **los requisitos se tiran como si fueran un pie de página**. Lo único que sobrevive con el número al inicio
de una línea es la fila de la **tabla de tailoring del anexo** («Clause | Description | A B C D», Y/N por clase), así que
la regla encuentra una sola página y la da por buena: la de la tabla (p. 104 a 112), no la del requisito. Los
10 casos de la muestra son de este tipo (n.º 9 a 18: 6.3.5.21, 7.2.3.5, 5.4.3.2, 6.2.1.1, 6.2.1.5, 6.3.1.2, 6.3.7.2,
6.3.6.1, 7.2.3.4, 6.2.4.1); en todos el recorte muestra una fila de tabla. Es un defecto de la implementación de la regla
(comparte el filtro de líneas repetidas), no de la idea; corregirlo y volver a muestrear es lo que **no** hago aquí.

Las **30 con título** acertaron todas, incluidas las 8 de CORE, las 8 de handbooks Word y las 14 de handbooks de
origen PDF. La segunda extracción de texto (pdfium) también «encontraba» la cabecera en los 40: una comprobación
de que el número está en la página no habría detectado el error; lo detectó mirar el recorte.

**No se itera.** La muestra y la regla son las preregistradas. Lo que el dato permite al chat decidir, sin que lo
decida yo: mostrar la página solo para las cláusulas con título (30 de 30, 26.150 en la tabla) y retirarla a las
sin título; o dejarlo como está. Cambiarlo es poner `PAGE_SHOWN = True` y excluir las sin título en `pages.py`,
más una muestra nueva. O, si se quiere la página también de los requisitos, que el índice no filtre las líneas numeradas y una muestra nueva.

## Medida

**Cobertura de la página** (cláusulas citables con página; por documento en `data/diagnostics/s20c/pages_by_document.csv`):

| Origen | Documentos | Cláusulas | Con página | Ambiguas | Sin cabecera |
|---|---|---|---|---|---|
| `.docx` | 90 | 12.415 | 10.797 (87,0 %) | 224 | 1.394 |
| `.doc` | 81 | 8.055 | 7.289 (90,5 %) | 31 | 735 |
| PDF | 31 | 8.196 | 8.144 (99,4 %) | 19 | 33 |
| **Total** | **202** | **28.666** | **26.230 (91,5 %)** | **274** | **2.162** |

Por grupo: CORE 1.449 de 1.851 (78 %). Doce documentos quedan por debajo del 50 % (ECSS-E-HB-20-01A 2 de 121,
E-ST-50-11C 209 de 446, E-HB-10-03A 100 de 320, E-ST-50-13C 16 de 95…): su cabecera del Word no coincide palabra a
palabra con la del PDF, o los títulos se parten de otro modo; sin página es lo seguro.

**Figuras** (`data/figures/figures.json`, 239 MB):

| Formato de origen | Registradas | Con imagen | Cómo |
|---|---|---|---|
| PNG | 1.025 | 1.025 | tal cual |
| JPEG / JPG | 477 | 477 | tal cual |
| GIF | 2 | 2 | tal cual |
| EMF | 1.206 | 1.206 | convertidas a PNG |
| WMF | 2.258 | 2.258 | convertidas a PNG |
| TIFF | 5 | 5 | convertidas a PNG |
| PDF (vectorial) | 4.999 | 0 | `pdf_vector`: «figure not shown — see the source» |
| **Total** | **9.972** | **4.973** | 0 conversiones fallidas, 0 formatos no servibles |

El frontend no pinta las imágenes de más de 600 kB (36 de 4.973): salen con la nota de «no mostrada».

## Decisiones de diseño que tomé dentro del brief (para que el chat las vea)

1. **La conversión EMF/WMF vive en el pipeline, no en la imagen Docker.** El brief la condiciona a que haya un
   conversor «que funcione en la imagen Docker sin dependencias pesadas». Lo resuelvo sacándolo de la imagen: LibreOffice
   (que el pipeline ya necesita) convierte al exportar, y la API solo lee ficheros de `data/figures/`, montado de solo lectura.
   Sumé TIFF (5 figuras), que un navegador no pinta, a lo convertible. Recorto con Pillow el folio blanco que
   LibreOffice deja alrededor de cada dibujo (pasa a ser dependencia directa; ya estaba en el lock).
2. **El enlace va bajo la cabecera de la tarjeta, no al final.** Una cláusula larga tiene decenas de líneas de verbatim
   y el enlace al final quedaba fuera de vista en el panel con scroll. Las **figuras sí van bajo el verbatim**, como dice el
   brief. El enlace es «ECSS-… on ecss.nl ↗ · published <fecha>», pestaña nueva, solo `https`.
3. **Las imágenes viajan como `data:` URI** del frontend al componente: el navegador no alcanza el backend por el
   nombre que usa el frontend en Compose. Con caché de una hora y el tope de 600 kB.
4. **`sources` se añade en el router**, tras verificar, también a las respuestas del catálogo, y es de mejor esfuerzo: si
   la consulta falla, se sirve sin `sources`. El enlace sale de `document_revisions`, así que una cita de una revisión
   sustituida sigue llevando a la página de **esa** revisión; la página de cláusula solo existe para la vigente.
5. **El esquema público de `QueryResponse` cambió** (campo `sources`): el test que fija su hash lleva el hash nuevo.
6. **Compose:** `init` monta `data/source_assets/` y `data/figures/`, la API `data/figures/`, todo de solo lectura; el
   `Dockerfile` copia `corpus/figures.py`. Aplicada la migración `0010` a la base servida (`rag_ecss_202`), imágenes
   reconstruidas y `init` cargó 26.230 páginas y 9.972 figuras. **No tocó `documents` ni `chunks`.**
7. **`corpus.update`** encadena `corpus.pages` y `corpus.export_figures` tras la puerta y la carga de las dos tablas tras
   la de los chunks; un `--dry-run` no escribe nada de esto.

## Incidencias del UAT, declaradas

- La primera captura pintó las miniaturas con `loading="lazy"` y no se cargaron las del panel con scroll; además los
  recortes enteros de página no enseñaban el bloque de fuente. Quité el `lazy` (las imágenes ya vienen en la
  respuesta) y **volví a pintar las respuestas ya guardadas con un proxy** delante de la API que devuelve la respuesta
  almacenada para su pregunta y reenvía lo demás (las imágenes, de la API real). **Sin segunda llamada al modelo**; el
  coste es el de la única pasada.
- La regla de contraste de axe se salta sola en el móvil con la hoja de la cita abierta (`getCellFromPoint`); la medí de
  nuevo con una ventana lo bastante alta para que la hoja no desplace: 0 violaciones, medida (`measured`), en las tres
  preguntas a 1440 px y a 390 px.

## Lo que sigue abierto para el chat

1. **G1 falló:** decidir si la página se muestra solo para las cláusulas con título (ver «Por qué falla»).
2. **#93** (`watch`, nueva): 200 figuras sin pie porque su pie tiene estilo de pie de tabla. Arreglarlo cambia `embed_text`
   y mueve la huella: aplica la regla del plan (D1 ≤ 1/3 de las consultas → evaluación acotada; si no, completa).
3. 4.999 figuras de documentos de origen PDF no tienen imagen (gráficos vectoriales sin parte de imagen): salen con la
   nota. Rasterizarlas desde el PDF sería trabajo nuevo.
4. El **veredicto de los 3 casos del UAT** (`S20-uat-3.md`) y el juicio de las 40 páginas (exportación abajo).

## Exportación de las 40 páginas para el juicio

`data/diagnostics/s20c/pages40/`: `01.png` a `40.png` (la página recortada alrededor de la cabecera), `sheet1.png` a
`sheet8.png` (cinco por hoja, con documento, cláusula, título y página en cada rótulo) y `sample.json` (cada par con su estrato,
la página, la comprobación de la segunda extracción y mi veredicto visual: `correct`/`wrong` y por qué). Semilla 20, estratos:
CORE con título 8, CORE sin título 10, handbook Word con título 8, handbook de origen PDF con título 14 (solo hay cláusulas
sin título con página en Q-ST-80C, así que no hay estrato sin título en PDF ni en handbooks).

## Estado final

Rama `s20-versiones-fuente`: un commit con push, `closes #17`. Pila servida (`rag_ecss_202`) migrada a `0010` y
recargada con la imagen nueva. Los datos de trabajo de S20 (`rag_ecss_upd`, `data/processed.s20-pre/`,
`data/processed.s20-A/`, `data/processed.s20-pre-old/`) siguen en su sitio hasta el cierre de la sesión.
