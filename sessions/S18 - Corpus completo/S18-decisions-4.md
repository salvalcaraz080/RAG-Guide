# S18 · Decisions 4 — Contabilidad de objetos y oráculo de cobertura contra el PDF

Rama `s18-corpus-completo`, sobre `105246e`. **Coste LLM real: 0 USD.** Red solo contra ecss.nl
(los PDF de los 171 con Word). Medición en `data/diagnostics/s18c/`. Avanza #14 y #78; no las cierra.

## 0 · Calibración del oráculo (escrita **antes** de la pasada completa)

Cinco documentos que se dan por buenos: **E-ST-40C Rev.1, Q-ST-80C Rev.2, M-ST-40C Rev.1, E-ST-70-41C**
(Word `.docx`) y **E-ST-10-06C** (`.doc` convertido). Chunks de `s18b2`, idénticos a los de `s18c`
por G1. Sus PDF se descargaron primero; los otros 166 no se habían mirado.

**Qué compara el oráculo.** Texto citable (unión de `cite_ref.text` de los chunks del documento)
frente a la capa de texto del PDF, ambos pasados a palabras (NFKC, comillas y guiones unificados,
minúsculas). Del PDF se quitan: portada e índice (todo lo anterior a la página de `1 Scope` sin
puntos guía), encabezados y pies repetidos (línea en ≥ 40 % de las páginas, con dígitos
enmascarados), números de página, líneas de índice con puntos guía y las **líneas de título de
cláusula** (el título es metadato de la cláusula, no texto citable: se compara aparte, como
cláusula). Se quita la etiqueta de lista al comienzo de línea (`a.`, `5.2.1`, `(b)`) porque la
imprime el motor de listas de Word y en el chunk vive como metadato. Cobertura por **shingles de
palabras**, en las dos direcciones, ponderada por caracteres.

**Qué se vio en la calibración, antes de ajustar nada:** con portada, índice y encabezados fuera pero
con etiquetas y títulos dentro, la cobertura del PDF era del 87–95 % (por debajo del 90 % de P1 en 4 de 5). Mirando las corridas
no cubiertas, la causa era **normalización**, no pérdida: números de cláusula, etiquetas de lista y
títulos que el PDF imprime y el chunk guarda como metadato. Se añadieron esas tres reglas
(solo de normalización, no se tocó ningún umbral) y entonces:

| Documento | % del PDF en los chunks | % de los chunks en el PDF | Huecos ≥ 15 palabras |
|---|---|---|---|
| E-ST-10-06C (`.doc`) | 93,4 | 98,2 | 2 |
| E-ST-40C Rev.1 | 91,9 | 89,4 | 20 |
| E-ST-70-41C | 96,5 | 97,0 | 25 |
| M-ST-40C Rev.1 | 91,8 | 90,9 | 12 |
| Q-ST-80C Rev.2 | 91,0 | 80,8 | 26 |

**P1 no se dispara**: los cinco quedan por encima del 90 % del PDF. Lo que queda sin cubrir son
matrices de DRD, tablas de valores, listas de abreviaturas, bibliografía y etiquetas de lista a mitad
de línea: contenido real de tabla, no normalización pendiente.

**Parámetros fijados (no se ajustan después):**

| Parámetro | Valor | Por qué |
|---|---|---|
| Palabras por shingle | 4 | menos de 4 palabras seguidas no es evidencia de coincidencia |
| N, hueco localizado | **15 palabras** seguidas sin cubrir | con N menor, el ruido de formato (números sueltos) domina; con 15 los huecos de los cinco son tablas, figuras, abreviaturas y bibliografía |
| Alarma, % del PDF en los chunks | **< 85 %** | el mínimo de los cinco buenos es 91,0 |
| Alarma, % de los chunks en el PDF | **< 75 %** | el mínimo de los cinco buenos es 80,8 |


## 1 · Contabilidad de objetos (`object_coverage`)

El parser cuenta cada objeto del fuente y le asigna sección y destino; no cambia lo que extrae.
`object_coverage` va como **último campo** del JSON de `processed/`; ningún chunk lo lee.
**G1 cumplida:** los 56.013 chunks de `s18c` son idénticos, uno a uno por hash, a los de `s18b2`.

**Consecuencia que el brief no recogía (para el chat):** `input_fingerprint` hashea los JSON de
`processed/`, así que el campo nuevo cambia la huella en cuanto se vuelva a parsear a `processed/`,
aunque ningún chunk cambie. No se ha promovido nada (G0), pero la próxima promoción moverá la huella y
con ella la `output_key`. Como S19 re-embebe el corpus completo, no cuesta nada extra; si se promoviera
antes solo el parser, sí. Los JSON antiguos siguen cargando (el campo es opcional al leer).

### Objetos por tipo, en los 171 DOCX (todos tienen alguno `dropped`)

| Tipo | Total | Documentos | Destino |
|---|---|---|---|
| Campos | 48.409 | 171 | 26.676 `kept` (el resultado del campo es texto normal: `REF`, `SEQ`, `STYLEREF`, `SUBJECT`…); 21.733 `dropped`, casi todos `PAGEREF` de índices (10.471, `navigation_index`) y `REF` dentro de tablas aplanadas (7.699) |
| Imágenes | **2.827** | 171 | 100 % `dropped`: 1.996 `image_not_extracted`, 769 en celdas aplanadas, 62 en tablas descartadas o marcadas. Formato: png 1.081, emf 753, wmf 486, jpeg 439, jpg 58, tiff 7, gif 2, desconocido 1 |
| Cuadros de texto | **2.472** | 171 | 100 % `dropped` (`text_box_skipped`: 2.356; el resto, dentro de tablas). Contienen **2 tablas** |
| OLE | **2.575** | 117 | 100 % `dropped`. Por ProgID: `Equation.3` 1.355 (23 documentos), sin ProgID 692 (52), `Word.Picture.8` 151, `Visio.*` 101 (23), `PowerPoint.*` 135, `Equation.DSMT*` 46 (2), `Word.Document.*` 36, `Equation.2` 17, `Excel.*` 13 (7), Acrobat 12, PBrush 7, Visio Viewer 5, Corel 3, Designer 2 |
| Ecuaciones OMML | **972** `m:oMath` + **495** `m:oMathPara` | 48 / 41 | 100 % `dropped` (`omml_not_extracted`; 755 en celdas de tablas y 712 fuera de ellas) |
| Controles de contenido | 156 | 82 | 155 `dropped` (144 de bloque con su `TOC`, 11 en tablas), 1 `kept` |
| Gráficos / diagramas | 8 | 4 | `unclassified` (7 `chart`, 1 `diagram`) |

Las cifras de imágenes difieren de las del brief 1 (5.432): allí se contaban también la copia de
`mc:Fallback` y la imagen de previsualización de cada OLE; aquí cada objeto cuenta una vez.

## 2 · Oráculo contra el PDF: la pasada completa

171 PDF descargados a `data/diagnostics/s18c/pdf/` (238 MB; 0 fallos de red; **cero** escrituras en
`data/raw/`). Parámetros de la sección 0, sin tocar. Tabla completa: `data/diagnostics/s18c/oracle.csv`
(una fila por documento) y `gaps.csv` (2.979 huecos).

**Conjunto:** mediana **92,1 %** del PDF en los chunks (125 de 171 por encima del 90 %, 23 por encima
del 95 %); mediana 95,6 % de los chunks en el PDF. Alarmas: **7** por `pdf_not_in_chunks` y **5** por
`chunks_not_in_pdf`. En 5 documentos no se encontró `1 Scope` y no se recortó la portada (E-ST-70-01C,
Q-ST-70-16C, E-HB-20-01A, E-HB-50A, E-HB-60A): su cifra está algo penalizada. Los huecos suman
**130.344 palabras** de 3.116.168 del PDF (4,2 %).

### Las 20 peores (por % del PDF en los chunks)

| Documento | % PDF en chunks | % chunks en PDF | Huecos | Palabras en huecos | Páginas | Alarma |
|---|---|---|---|---|---|---|
| Q-ST-70-40C | 71,1 | 95,8 | 17 | 1.479 | 43 | pdf |
| Q-ST-20-30C | 81,4 | 57,7 | 13 | 255 | 54 | pdf |
| E-HB-20-40A | 82,1 | 96,5 | 156 | 13.524 | 235 | pdf |
| E-ST-70-32C | 82,3 | 82,9 | 60 | 1.818 | 139 | pdf |
| E-ST-50-15C | 84,2 | 84,9 | 36 | 2.009 | 97 | pdf |
| Q-ST-70-39C | 84,5 | 89,2 | 26 | 1.085 | 72 | pdf |
| Q-ST-70-16C | 84,7 | 89,7 | 35 | 1.367 | 94 | pdf |
| E-HB-20-01A | 85,1 | 84,1 | 62 | 9.034 | 140 | — |
| E-ST-70-31C (vivo) | 85,1 | 86,4 | 66 | 1.639 | 240 | — |
| E-ST-20-20C | 85,2 | 72,2 | 9 | 163 | 61 | chunks |
| S-ST-00-01C Rev.1 | 85,8 | 90,3 | 17 | 747 | 61 | — |
| Q-ST-70-17C | 85,8 | 89,7 | 16 | 593 | 45 | — |
| E-ST-50-51C | 86,1 | 97,4 | 2 | 75 | 15 | — |
| Q-ST-70-46C Rev.1 | 86,3 | 92,2 | 7 | 432 | 33 | — |
| E-ST-70-01C (vivo) | 86,6 | 98,4 | 10 | 550 | 42 | — |
| E-ST-50-13C | 86,7 | 97,1 | 48 | 2.750 | 101 | — |
| Q-ST-70-13C Rev.1 | 86,9 | 96,2 | 6 | 281 | 24 | — |
| E-AS-50-21C Rev.2 | 87,0 | 93,9 | 2 | 49 | 12 | — |
| E-ST-10-04C Rev.1 | 87,0 | 79,7 | 104 | 11.354 | 208 | — |
| E-HB-60A | 87,0 | 94,0 | 13 | 659 | 40 | — |

**Alarma inversa (chunks que el PDF no contiene), 5 documentos:** E-ST-20C Rev.2 (40,6 %, 68.343
palabras de chunk frente a 49.990 del PDF), E-AS-50-25C Rev.1 (68,3 %), Q-ST-10C Rev.1 (62,0 %),
E-ST-10-02C Rev.1 (72,0 %), E-ST-20-20C (72,2 %). No sé aún si el DOCX difiere de la revisión del PDF,
si hay texto duplicado entre chunks o si la capa de texto del PDF pierde páginas; **queda para el
brief 5, con prioridad sobre E-ST-20C Rev.2**.

## 3 · Cruce con `object_coverage`

De las **130.344 palabras en huecos**, `object_coverage` (o una tabla marcada, descartada o de
referencias en la misma cláusula) explica **45.785 (35 %)**; **84.559 (65 %)** no las explica nada que
el parser estuviera contando. Explicadas, por clase (una misma pasada puede nombrar varias): OLE 22.771,
imagen 15.748, tabla de referencias 9.921, OMML 4.536 + 3.466, cuadro de texto 3.714, tabla descartada
3.177, tabla marcada 489.

**Sin explicar, por clase:** numérica 43.067 palabras (matrices, tablas de valores, ecuaciones que
llegan como número), prosa 35.676, reordenada 5.816 (están en la cláusula, en otro orden: tablas
aplanadas). Casi todo cae en el cuerpo (los anexos suman 5.421 palabras). Dónde se concentra: **E-HB-20-40A (13.167
palabras), E-ST-10-04C Rev.1 (8.547), E-HB-20-01A (8.418)**, E-ST-50-13C (2.706) y E-ST-50-11C (2.672).

Ejemplos de lo que nadie estaba contando:
- **Bibliografía de un handbook**: `E-HB-20-40A` p. 226, 182 palabras («ACM transactions on computer
  systems vol 14 … hypervisor based virtualization…»).
- **Tabla de valores**: `E-ST-10-04C Rev.1` p. 144, 81 palabras de la forma `1 91e 11 1 20e 08 …`
  (datos de flujos).
- **Texto de un diagrama**: `E-ST-50-11C` p. 203, 63 palabras («switch matrix … entity attribute…»).
- **Tabla de DRD con muestra de informe**: `E-HB-10-02A` p. 68, 106 palabras («program name … vcd
  header stage»).
- **Tabla comparativa**: `E-HB-20-40A` p. 204, «Table 16-2 main features of the radiation sources
  available for TID testing».
- **Lista de normas de referencia**: `E-ST-20-08C Rev.2` p. 17, 55 palabras («semiconductor devices
  mechanical and climatic test methods part 26 …»).

## 4 · Impacto en los 26 vivos

Mediana de PDF en chunks de los vivos: **93,5 %** (mínimo 85,1 % en E-ST-70-31C). Los 26 tienen algún
hueco sin explicar: **14.052 palabras en huecos, 2.938 explicadas y 11.114 sin explicar** (con la
medida del cruce original, antes de contar las tablas de referencias). Objetos descartados en los
vivos (sin campos): 309 imágenes, 222 cuadros de texto, 200 OLE, 78 `omml_para` y 144 `omml`.

| Vivo | % PDF en chunks | Huecos (palabras) | Objetos descartados |
|---|---|---|---|
| E-ST-70-31C | 85,1 | 1.639 | 156 imágenes, 112 OLE, 23 cuadros |
| E-ST-70-01C | 86,6 | 550 | 5 imágenes, 1 OLE, 1 cuadro |
| Q-ST-10C Rev.1 | 89,8 | 401 | 1 imagen, 1 cuadro (alarma de chunks: 62 %) |
| E-ST-80C | 90,2 | 305 | 5 imágenes, 1 OLE |
| E-ST-10-03C Rev.1 | 90,5 | 851 | 36 OMML, 6 OMML de párrafo, 17 OLE, 5 imágenes |
| E-ST-10-02C Rev.1 | 90,8 | 457 | 2 OLE, 1 imagen (alarma de chunks: 72 %) |
| Q-ST-80C Rev.2 | 91,0 | 708 | 4 OLE |
| Q-HB-80-04A | 91,6 | 1.619 | 4 imágenes, 8 cuadros, 6 OLE |
| M-ST-40C Rev.1 | 91,8 | 307 | 10 OLE, 6 imágenes |
| E-ST-40C Rev.1 | 91,9 | 479 | 6 OLE, 2 imágenes |
| E-ST-10C Rev.1 | 91,9 | 516 | 3 OLE, 2 imágenes |
| E-ST-70-41C | 96,5 | 986 | **108 OMML + 72 OMML de párrafo**, 5 imágenes |
| (los 14 restantes) | 93,1–97,8 | ≤ 1.152 | ≤ 51 imágenes, ≤ 90 cuadros (E-HB-40A) |

E-ST-70-41C, el único con ecuaciones OMML entre los vivos, tiene la mejor cobertura de caracteres de
los grandes porque sus 180 ecuaciones son una fracción pequeña del texto; eso no significa que
las ecuaciones estén en el chunk, y no están.

## 5 · Guardas

| Guarda | Resultado |
|---|---|
| **G0** contrato intacto | `corpus/manifest.yaml` sin cambios (`git diff` limpio); `data/processed/chunks.json` con el mismo hash (`46adb833db888d8f`) y la huella `ab3fce8b5cb1a0d4`; la BD no se abre. Todo bajo `data/diagnostics/s18c`. **Cumplida** |
| **G1** chunks idénticos | 56.013 de 56.013 idénticos a `s18b2`. **Cumplida** |
| **G2** `data/raw/` intacto | 202 ficheros, hash combinado `56ff8ec276255598`, el más reciente modificado el 29-nov (anterior a este brief). **No había un hash de línea base guardado de antes**: lo que se comprueba es que ningún fichero cambió desde el cierre del brief 1 (mtime) y que esta pasada no escribe ahí (los PDF van a `s18c/pdf/`). Parcial; el hash queda registrado para compararlo desde ahora |
| **P1** (parada preregistrada) | No se dispara: los 5 de calibración quedan por encima del 90 % |

## 6 · Orden de reparación que propone CC (brief 5)

1. **Investigar los 5 documentos con alarma inversa** (E-ST-20C Rev.2 primero): ¿DOCX y PDF son la misma
   revisión? ¿Hay texto duplicado entre chunks? Es la única señal de que el chunk contiene algo que el
   documento publicado no, y es más grave que un hueco.
2. **Ecuaciones OMML y OLE `Equation.*`** (1.467 ecuaciones OMML y 1.418 OLE `Equation.*`; 22.771 palabras de hueco explicadas por OLE de cualquier tipo y
   8.002 por OMML): son contenido normativo en E-ST-70-41C, E-ST-10-03C y los de la serie 10-04. OMML es
   texto estructurado y se puede linealizar; OLE `Equation.3` exige leer el binario o tomar la imagen
   de previsualización.
3. **Tablas con datos numéricos y matrices de DRD** (43.067 palabras sin explicar): hoy se aplanan o se
   marcan; el hueco sugiere que algunas se pierden o se reordenan. Va con #15, no con este brief.
4. **Cuadros de texto** (2.472): 100 % descartados; solo dos contienen una tabla.
5. **Imágenes** (2.827) y **diagramas** (texto de figuras): decidir si la figura es citable (ruta de
   figura/leyenda) o se declara fuera del alcance. Es decisión de producto, no de parser.
6. **Bibliografías** de handbooks: la sección entra en `references.json`, no en el chunk; decidir si se
   cita.
7. Los 5 documentos sin `1 Scope` detectado: mejorar el recorte de portada del oráculo antes de
   usarlo como puerta.

## Limitaciones del oráculo (para no sobreleer las cifras)
- Es una **medida**, no una puerta: la cobertura del PDF depende de cómo la capa de texto ordena y
  parte las líneas, y de las reglas de normalización fijadas arriba.
- «Explicado» significa que había un objeto descartado o una tabla en esa cláusula, no que ese objeto
  sea la causa exacta del hueco.
- El texto del hueco guardado son sus primeras 40 palabras; la clase `reordered` se calcula con ellas.
