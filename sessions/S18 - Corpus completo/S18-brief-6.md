# S18 · Brief 6 — Ecuaciones y figuras (#78) y bibliografías

**Rama:** `s18-corpus-completo`, sobre el commit de 5 + 5b (ver «Remate del 5b»). Un commit, con push. **Coste LLM: 0 USD.** Sin
red. **Issues:** cierra **#78** si se cumplen las guardas; `refs #14`.

## Remate del 5b (primero, en su propio commit)

Veredicto del 5b: `ok`. G2′ falla solo porque la marca rompe los shingles, y el texto tachado sigue
completo en el chunk. Decisión del chat: **opción (a)**.

1. **Normalización del oráculo:** antes de hacer shingles, el oráculo quita de los chunks los tokens de
   las **marcas que emite el propio sistema**: `[deleted:` y su `]` de cierre, el texto tachado se
   conserva. Se generaliza ya a las marcas de este brief: `[Figure …]`, `[Equation (image): …]`
   enteras, y los delimitadores `$`/`$$`. El LaTeX de dentro se compara tal cual, y no se espera que
   coincida con el PDF. Es una regla de normalización, como las etiquetas de lista. Los parámetros de
   la §0 de decisions-4 no cambian. Con test.
2. Se rehace **G2′** sobre `s18e` con la regla. Si sigue fallando algún documento, se para.
3. **Commit de 5 + 5b** (`fix: …`, `refs #14`), con `CHANGELOG.md` y `S18-decisions-5b.md` al día y
   push. `corpus/omml.py` y lo que ya exista del brief 6 **no** entran en ese commit.

El brief 6 parte de ese commit. `s18e` es su línea base.

## Objetivo

Que ninguna ecuación ni figura desaparezca sin dejar rastro. Las ecuaciones OMML pasan a texto citable;
las ecuaciones OLE y las figuras se guardan como fichero con su cláusula y dejan un marcador en el
chunk. Datos del brief 4: 1.467 OMML (972 en línea y 495 de párrafo), 1.418 OLE `Equation.*`, unos
1.150 OLE más de otros tipos y 2.827 imágenes. Hoy todo eso se descarta.

## Decisiones cerradas

- **OMML a LaTeX con un recorrido propio**, sin dependencia nueva. En línea, `$…$`; `m:oMathPara`,
  `$$…$$`. Se cubren `m:f`, `m:sSub`, `m:sSup`, `m:sSubSup`, `m:rad`, `m:nary`, `m:d`, `m:func`, `m:acc`,
  `m:bar`, `m:m` (matriz), `m:eqArr`, `m:limLow`/`m:limUpp` y `m:r`/`m:t`. Un elemento desconocido
  emite el texto de sus `m:t` en orden y cuenta como `omml_partial` en `object_coverage`.
- **OLE de ecuación** (`Equation.*`, `Equation.DSMT*`): se guarda su vista previa (`v:imagedata`
  dentro de `w:object`) como figura de tipo `ole_equation`. En el chunk va `[Equation (image): <fig_id>]`.
  El binario MTEF no se lee.
- **Figuras:** se guardan las imágenes (`a:blip`, `v:imagedata` fuera de un OLE de ecuación) y las
  vistas previas del resto de OLE (Visio, PowerPoint, `Word.Picture`, Excel, sin ProgID). En el chunk va
  `[Figure: <pie de figura> (<fig_id>)]`, o `[Figure (<fig_id>)]` si no tiene pie. El pie es el párrafo
  de estilo de caption (`caption*`, `figtitle`, `annex:fig*`) más cercano dentro de la misma sección,
  a ±2 párrafos. **La figura es citable como parte de su cláusula:** la cita sigue siendo la cláusula.
  No se describe ni se transcribe el contenido de la figura.
- **Ficheros de figura:** se convierten EMF y WMF a PNG (LibreOffice headless; si falla, se guarda el
  original y se anota `conversion_failed`). Van a `<out>/figures/<doc_key>/<fig_id>.<ext>`, con un
  `figures.json` por pasada: `fig_id`, documento, cláusula, pie, tipo (`image`, `ole_equation`,
  `ole_<progid>`), formato de origen, formato guardado, sha256 y tamaño. `fig_id` se deriva del
  documento, la cláusula y el ordinal dentro de la cláusula (`<doc>#<clause>::f<n>`). Este brief solo
  escribe bajo `--out`.
- **Bibliografías:** la sección o el anexo cuyo título es «Bibliography» (sin distinguir mayúsculas,
  con o sin número) se excluye del texto citable con motivo `bibliography`. Es una regla, no una lista
  de documentos. Las referencias normativas (§2) no se tocan.
- **Fuera de este brief:** los cuadros de texto (2.472, unas 3.700 palabras de hueco explicado) y el
  texto dentro de los diagramas. Se abre una issue `watch` con el dato.

## Guardas preregistradas

- **G0 · Contrato intacto:** `corpus/manifest.yaml`, `data/processed/`, la base, la huella
  `ab3fce8b5cb1a0d4` y `data/raw/` (`56ff8ec276255598`). Medición con
  `full_pass --out data/diagnostics/s18f` frente a `s18e`.
- **G1 · El cambio es solo añadir:** en cada chunk, quitar las ecuaciones (`$…$`, `$$…$$`) y los
  marcadores (`[Equation (image): …]`, `[Figure…]`) debe dar exactamente el texto de `s18e`. Las únicas
  excepciones permitidas son las secciones de bibliografía (declaradas antes con el barrido) y los
  cambios de troceo que provoque el crecimiento del texto (sub-chunks), que se reportan por documento.
  Cualquier otra diferencia hace parar.
- **G2 · Contabilidad cerrada:** en `object_coverage`, OMML, OLE e imagen acaban `kept`, o `dropped`
  solo con motivo explícito (`conversion_failed`, `in_discarded_table`, `navigation_index`).
  `unclassified` = 0 para esos tres tipos.
- **G3 · Transcripción correcta:** muestra de 12 ecuaciones OMML (6 de E-ST-70-41C, 4 de E-ST-10-03C
  Rev.1 y 2 de handbooks), con el LaTeX emitido junto a la ecuación en el PDF (captura de la página).
  Si más de una no es equivalente, se para.
- **G4 · El oráculo:** en ningún documento baja `pdf_in_chunks_distinct`, salvo en los de bibliografía,
  donde se reporta la bajada. Se reporta la subida en los documentos con OMML.

## Entregables

- `S18-decisions-6.md`:
  - objetos por tipo y destino, antes y después;
  - figuras guardadas (número, MB, conversiones fallidas);
  - la tabla de G3 con las capturas en `data/diagnostics/s18f/g3/`;
  - G0 a G4;
  - crecimiento de tokens y de los chunks de más de 512;
  - secciones de bibliografía excluidas;
  - los vivos que cambian.
- Issue `watch` de cuadros de texto y texto de diagramas.
- Sin UAT: el producto servido no cambia. Servir las figuras va en S19 con #17.
- `CHANGELOG.md`; `ARCHITECTURE.md` §5 (qué texto citable produce el parser y el formato de los
  marcadores); `corpus/RUNBOOK.md` (`figures/`). Un commit (`feat: …`, `closes #78`, `refs #14`), push.

## Qué NO hacer

- No describir ni transcribir figuras con un modelo de visión u OCR.
- No leer MTEF.
- No promover nada a `data/processed/` ni embeber.
- No tocar el troceo de tablas (S19, #15).
