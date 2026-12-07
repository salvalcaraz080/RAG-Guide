# S18 · Brief 5 — Alarma inversa: texto en los chunks que el PDF publicado no contiene

**Rama:** `s18-corpus-completo`, sobre `5db1cf9`. Un commit, con push. **Coste LLM declarado: 0 USD.**
Sin red. **Issues:** avanza #14.

## Veredicto del brief 4

`ok`. Se acepta el orden de reparación de CC (`S18-decisions-4.md` §6) con estas decisiones:

- **Huella:** el parser no se promueve a `processed/` antes del re-embebido de S19.
- **Figuras:** son citables como parte de su cláusula. Brief 6.
- **Bibliografías de handbooks:** fuera del texto citable. Se descartan con motivo propio
  (`bibliography`) en el brief 6, por regla y no por documento.
- **Tablas numéricas y matrices de DRD:** S19, con #15.
- **Oráculo:** el recorte de portada que falló en 5 documentos se arregla antes de que el oráculo sea
  puerta (S19). No va en este brief.

## Objetivo

Explicar, en los 5 documentos con alarma inversa, por qué hay texto en los chunks que el PDF publicado
no contiene, y reparar las causas del parser. Es el fallo más grave posible para el producto, porque
significa citar como del estándar un texto que el estándar publicado no tiene. Dos de los cinco están
en el corpus vivo.

Documentos: **E-ST-20C Rev.2** (40,6 %; 68.343 palabras de chunk frente a 49.990 del PDF), E-AS-50-25C
Rev.1 (68,3 %), **Q-ST-10C Rev.1** (62,0 %, vivo), **E-ST-10-02C Rev.1** (72,0 %, vivo) y E-ST-20-20C
(72,2 %).

## Tarea 1 — Diagnóstico con hipótesis preregistradas

Para cada documento se mide cada hipótesis y se reparte el exceso de palabras entre ellas. Lo que
quede sin repartir se declara así, no se fuerza.

- **H1 · Revisión distinta:** el DOCX y el PDF no son la misma edición (fecha, revisión o change log
  en la portada o en el registro de cambios de cada uno).
- **H2 · Control de cambios:** texto borrado (`w:del`, `w:moveFrom`) o insertado con formato que
  llega al chunk. También el texto tachado como marca editorial («deleted text with strikethrough»
  aparece en E-AS-50-25C).
- **H3 · Duplicación por celdas combinadas:** el aplanado de tablas repite el contenido de una celda
  combinada en cada celda que cubre.
- **H4 · Duplicación entre chunks:** el mismo texto en más de un chunk (solape, continuaciones o
  tabla citada desde dos cláusulas). Medido como palabras de shingle presentes en más de un chunk
  del documento.
- **H5 · Capa de texto del PDF incompleta:** páginas con texto en el DOCX y sin capa en el PDF, o
  tablas que el PDF dibuja como imagen.
- **H6 · Contenido oculto o condicional:** `w:vanish`, campos con texto alternativo o `mc:Fallback`
  extraído junto a `mc:Choice`.

Cada hipótesis se cuantifica con un ejemplo localizado (chunk y página).

## Tarea 2 — Reparación (solo causas del parser)

Las causas del parser (H2, H3, H4, H6, o las que aparezcan) se reparan con su test, **declarando
antes** los documentos que pueden cambiar: se barre la causa en los 171, no solo en los 5. Las
causas del fuente o del PDF (H1, H5) no se reparan: se documentan y, si es H1, se anota qué
revisión hay en `data/raw/` frente a la que publica ecss.nl.

**Parada preregistrada (P1):** si H2 explica exceso en algún documento vivo (texto borrado servido
como normativo), CC lo dice en la primera línea de decisions con los chunks afectados del corpus vivo
y su cláusula, repara y sigue. El chat decide si hace falta algo en producción antes de S19.

## Guardas

- **G0 · Contrato intacto:** `corpus/manifest.yaml`, `data/processed/`, la base, la huella
  `ab3fce8b5cb1a0d4` y `data/raw/` (hash combinado `56ff8ec276255598`). Medición con
  `full_pass --out data/diagnostics/s18d`.
- **G1 · Solo cambia lo declarado:** hash por chunk frente a `s18c`. Cualquier cambio fuera de la
  lista hace parar.
- **G2 · El oráculo mejora donde se repara:** en cada documento reparado, el % de chunks en el PDF sube
  y el % del PDF en los chunks no baja más de 0,5 puntos. Si baja más, se para: se habría quitado
  texto real.

## Entregables

- `S18-decisions-5.md`: el reparto del exceso por hipótesis y documento; las causas reparadas con la
  lista de documentos que cambian; antes y después del oráculo por documento; el resultado de P1;
  cuántos de los 26 vivos cambian.
- Sin UAT.
- `CHANGELOG.md`. Un commit (`fix: …`, `refs #14`), push.

## Qué NO hacer

- No empezar ecuaciones, figuras ni cuadros de texto (brief 6).
- No tocar el troceo de tablas más allá de la duplicación de H3 (S19, #15).
- No tocar los parámetros del oráculo.
