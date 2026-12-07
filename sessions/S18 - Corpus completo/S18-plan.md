# S18 — Corpus completo (F1 del roadmap, primera mitad)

**Fase:** F1 — corpus completo, validado y versionado. **Criterio de salida de F1:** los documentos
activos en la base; la evaluación aceptada sobre el corpus completo, sin regresión en el CORE; una
actualización incremental probada con una revisión real.

**Alcance de S18:** de F1, todo lo que va **antes de embeber**. Diagnóstico, decisión sobre los PDF y
generalización del parser, hasta que todos los activos parsean y chunkean sin regresión en los 26.
Versiones, re-embebido, ingesta y evaluación ampliada van en S19. Así el gasto real (embeddings y
arnés) se hace una sola vez, sobre un parser ya estable.

**Medida de cumplimiento de S18:**
- Todos los activos del inventario vigente con `parse_all` y `chunk_all` limpios (o una exclusión
  razonada y aceptada por Salva como decisión de alcance).
- Oráculo de render (`verify_parser`) sin fallos nuevos; los 26 actuales re-parsean idénticos
  (misma `input_fingerprint`, `ab3fce8b5cb1a0d4`) salvo los cambios que una issue declare.
- Coste LLM de la sesión: 0 USD.

## Issues

El mapa de S17 (`S17-decisions-1.md` §1) asigna a F1 las #12…#25. Las de la fase del roadmap son
#12–#18 y las de evaluación, #19–#25. Entran en S18:

| Issue | Qué | Brief |
|---|---|---|
| #12 | Diagnóstico de los activos sin embeber | 1 |
| #13 | Los PDF sin fuente Word | 2 |
| #14 | Generalización del parser; títulos de Q-ST-80C (E1-07) | 2–3 |
| #15 | Higiene del re-embebido (E1-05, E1-25, E1-26, E1-28) | 3, solo si el parser obliga a re-chunkear |

Quedan para S19: #16 (versiones), #17 (enlace a la fuente), #18–#25 (conjuntos y evaluación).

## Lo que ya se sabe (inventario del 2026-08-04)

- **202 activos:** 144 estándares y 58 handbooks. Fuente Word: 90 `.docx` y 81 `.doc`. **Sin fuente
  Word: 31**, de los que 30 son handbooks y 1 es un estándar (E-ST-60-10C, 2008).
- **Defecto del inventario:** 23 de los 31 son partes de dos handbooks multiparte (E-HB-31-01, 16
  partes, diseño térmico; E-HB-32-20, 8 partes) y **todas las filas apuntan al PDF de la Parte 1**.
  Hasta resolverlo, el «31» puede ser falso y el downloader bajaría 16 veces el mismo fichero.
- El inventario tiene cuatro meses. Re-scrapearlo da dos cosas: el conjunto de activos vigente y,
  quizá, una **revisión real publicada desde agosto**, que es justo el caso de prueba de la
  actualización incremental de S19.

## Decisiones del plan

- **Diagnóstico sobre copias, no sobre el contrato.** El brief 1 trabaja con un manifiesto y una
  salida de diagnóstico aparte (`data/diagnostics/s18/`). `corpus/manifest.yaml`, `data/processed/` y
  la base no se tocan. *Alternativa descartada:* editar el manifiesto ya, porque convertiría un
  diagnóstico en un cambio de corpus antes de saber qué rompe.
- **PDF: decidir con datos, no antes.** El brief 1 mide la capa de texto de cada PDF. Regla
  preregistrada para el brief 2: con capa de texto utilizable, extracción de texto (PyMuPDF o
  similar) hacia el mismo intermedio que `parse_ready`; un modelo de OCR a Markdown (tipo OCRia) solo
  para las páginas sin capa de texto o si la extracción pierde la estructura de cláusulas. Es la
  opción más simple que puede funcionar: un PDF nacido digital no necesita OCR.
- **Medir y reparar, en briefs separados.** El brief 1 no arregla nada del parser.

## Briefs previstos

1. **Diagnóstico** ✓ (`a9f1d2a`, cierra #12). 171 con Word parsean sin excepción; los 31 PDF tienen
   capa de texto y títulos numerados.
2. ~~Requisitos sin estilo `require:*`~~ **Descartado.** La premisa era falsa: la columna leída
   solo contaba requisitos con UID. La letra de requisito en la cita queda en #77 (`watch`).
3. ✓ (`105246e`, veredicto `ok`) **Fallos de verificación y estructura** (`S18-brief-3.md`): E-HB-10-12A (0 chunks y verificación «OK»: el verificador
   tiene que gritar), REC3 (tablas perdidas), REC2 e INV3, y clasificar fuente frente a parser en las
   secciones vacías y la numeración, empezando por los máximos.
4. ✓ (`5db1cf9`, `ok`) **Contabilidad de objetos y oráculo de cobertura contra el PDF** (`S18-brief-4.md`). Mide, no
   repara. La representación intermedia ya existe (`ParsedDocument`). Faltaban dos cosas: contar los
   objetos que van dentro de un párrafo y comparar con un oráculo independiente (los 202 tienen PDF).
   La evaluación aceptada no vio ecuaciones perdidas en documentos vivos (E-ST-70-41C, E-ST-70-31C):
   solo protege lo que mide.
5. ✓ (`ok` con remate 5b) **Alarma inversa** (`S18-brief-5.md`, `S18-brief-5b.md`). Resultado: era la linealización de tablas (cabeceras combinadas repetidas), no texto ausente. Fugas reales en el vivo, sin hotfix (S19 re-embebe): `moveFrom` duplica el «Expected output» en 21 requisitos de Q-ST-80C, y M-ST-40C L.6 sirve definiciones tachadas. Decidido: el tachado se marca `[deleted: …]`, no se quita. En 5 documentos, 2 de ellos vivos, hay texto en los chunks
   que el PDF publicado no contiene. Se diagnostica con hipótesis preregistradas (revisión distinta,
   control de cambios, celdas combinadas duplicadas, duplicación entre chunks, capa de texto del PDF,
   contenido oculto).
6. (`S18-brief-6.md`, remate `S18-brief-6b.md`) **Ecuaciones y figuras (#78)**, más cuadros de texto y bibliografías. Datos del brief 4: 1.467 OMML,
   OLE `Equation.*` 1.418, 2.827 imágenes, 2.472 cuadros de texto. Decidido: las OMML pasan a texto
   lineal; las OLE de ecuación y las figuras, a marcador con su vista previa guardada. La figura es
   citable como parte de su cláusula. Las bibliografías se descartan con motivo propio.
   **Las figuras se extraen y se guardan ya**, con su cláusula y su pie de figura, en
   `data/processed/figures/` más un `figures.json` (5.061 ficheros, 940 MB; el 70 % en EMF o WMF, que
   hay que convertir a PNG o SVG). Las vistas previas de las ecuaciones OLE entran por el mismo
   camino. El marcador del chunk lleva el `fig_id`. Servirlas va en S19 con #17. Detalle en #78.
7. (`S18-brief-7.md`, remate `S18-brief-7b.md`) **Ruta PDF** (#13): un adaptador que produce `ParsedDocument`, empezando por E-ST-60-10C. **Decidido: sin OCR.** Capa de texto con `pypdf` (+`cryptography`, que pasa a
   ser dependencia de producción del pipeline) hacia el mismo intermedio, con títulos por la
   numeración. Las 2 páginas sin capa de texto quedan fuera y marcadas. Va después de la ruta Word:
   los 31 son 30 handbooks informativos y un estándar (E-ST-60-10C, el primero en validar), pero
   suponen el 48 % de los tokens.

Pasan a S19, con el re-embebido: el tope de 512 tokens y el troceo de tablas (1.255 chunks en 95
documentos, el 63 % tablas), junto a #15. El coste estimado de embeber, 0,15 USD sin los PDF, no
condiciona nada.

## Riesgos

- **El `.doc` vía LibreOffice a escala:** 81 conversiones; hoy solo se han validado 11.
- **Estructura distinta fuera del software:** los handbooks térmicos y mecánicos tienen más
  ecuaciones, figuras y tablas numéricas que E-40 o Q-80. El oráculo de render puede no cubrirlo.
- **El extractor de referencias** (E1-24, #26) no está validado; el diagnóstico solo cuenta sus
  salidas, sin juzgarlas.
- **Licencia:** descargar e indexar para uso interno es lo que ya se hace con los 26. Nada se sirve
  a terceros.

## Guide

Probablemente S18 no gradúa nada. Candidato, si los números lo sostienen: «diagnóstico del pipeline a
escala, sin embeber, antes de generalizar» como nodo de decisión con su coste y lo que encontró.

## S19 (anticipo, decidido)

Todo lo que mueve la identidad va junto y una sola vez: troceo (tokenizador real, tablas por grupos
de filas con la cabecera repetida, `chunk_id` derivado de la estructura, #15), remapeo y ampliación
del golden set con preguntas que dependan de fórmulas, figuras y tablas, re-embebido e ingesta,
evaluación y aceptación, versiones con caché por hash (#16), enlace a la fuente y servir las figuras
(#17). **Prueba incremental con una revisión real:** no ha salido ninguna desde agosto. Se usa una
histórica: la revisión anterior de un documento vivo (p. ej. Q-ST-80C Rev.1, en los superseded) se
indexa como la vigente y luego se publica la siguiente por el camino incremental.
