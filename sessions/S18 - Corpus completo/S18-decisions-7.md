# S18 · Decisiones de los briefs 7 y 7b — Ruta PDF (#13) y bibliografías

**Cerrado.** Tras la parada en G3, el chat eligió la opción (a) como última iteración: títulos con
coletilla, párrafo «Bibliography» en Word y dos defectos del oráculo. La pasada final
(`data/diagnostics/s18j`) pasa G0, G1, G2 y G3′. Commit único de los briefs 7 y 7b con `closes #13`
y `refs #14`. Coste: **0 USD**, sin red.

## 0 · Guardas (pasada final de los 202, `data/diagnostics/s18j`)

| Guarda | Resultado |
|---|---|
| G0 · contrato intacto | Pasa: fingerprint `ab3fce8b5cb1a0d4`, hash de `data/raw` `109c7553295b5fa2`, `data/processed/` sin escrituras desde el 9-09, `manifest.yaml` sin cambios; la base no se tocó |
| G1 · los 171 Word | Pasa. Contra `s18g`: cambian 14 documentos, todos declarados, 66 chunks menos. Contra `s18h` (la parada): cambian 5, todos declarados (§ 4); se van 34 chunks y se recortan 2, siempre texto de una bibliografía, salvo el falso positivo de E-HB-20-05A (§ 2) |
| G2 · cobertura ≥ 95 % en los 31 | Pasa: de 96,0 % a 100 % |
| G3′ · solo los 4 residuales | Pasa (§ 2) |
| Q-ST-40-12C y E-HB-10-12A ≥ `s18f` | Pasa: 89,9 % → **93,4 %** y 96,2 % → **97,9 %** |

Además: `verify_parser` sin fallos duros en los 31 (1 aviso blando INV5 en E-ST-60-10C); 2.316 tests y
ruff en verde.

**Declaración previa**, barrida antes de la pasada (`data/diagnostics/s18h_suffix_declared.json`):
- títulos Word con coletilla: E-HB-20-01A («Bibliography for clause 4/5/6/8/9»), E-HB-20-05A
  («References of … insulations», ×4) y Q-ST-70-60C Rev.1 («References to acceptance criteria»,
  estándar: no aplica);
- párrafo normal «Bibliography»: E-ST-10-04C Rev.1, E-ST-20-07C Rev.2 y Q-ST-70-04C;
- PDF: E-HB-31-01 Part 5A (las dos de la parada); las demás líneas que empiezan por «References» son
  notas «References: …», cabeceras de columna o títulos numerados ya excluidos.

Cambiaron exactamente esos cinco Word y la Part 5A; Q-ST-70-60C Rev.1 no cambia.

## 1 · Qué se hizo

**Iteración final (decisión del chat del 5-dic):**

1. **Título con coletilla.** `is_bibliography_title` acepta un título que **empieza** por
   «Bibliography» (cualquier documento) o «References» (solo handbooks) y sigue con texto. Una línea
   con dos puntos o con puntuación final no es título: «References: Kreith (1962) [22]» es una nota
   de fuente bajo una figura (cientos en E-HB-31-01). En PDF sigue valiendo que «References» sin
   número necesita una entrada `[n` debajo.
2. **Párrafo «Bibliography» en Word.** Un párrafo no título cuyo texto es exactamente
   «Bibliography», dentro de un anexo o tras el último título del documento, abre la exclusión
   hasta el siguiente título de cualquier nivel. A mitad de documento y fuera de un anexo es prosa.
3. **Oráculo.** Un número de página no se quita si lo sigue el título que el índice da a ese
   capítulo: en Q-ST-40-12C el «1» de «1 Scope» caía donde suele ir el número de página. Un título
   numerado puede llevar punto tras el número a partir del segundo nivel («3.7. References»).
   Comprobado antes de la pasada: el cambio de números de página no altera la entrada del
   adaptador en ninguno de los 31 PDF.

Añadidos y desvíos de la primera pasada, **aceptados por el chat** el 5-dic:

1. **«References» sin número solo abre lista si la línea siguiente es una entrada `[n`.**
   «Bibliography» abre siempre. Sin esta condición, decenas de **cabeceras de columna** llamadas
   «References» (E-HB-31-01 Parts 5A, 6A, 7A, 14A, 15A) borraban miles de palabras de tablas.
2. **Un «Annex X» sin `(normative|informative)` se reconoce si le sigue su `X.1`.** Sin esto, en
   E-HB-32-22A la exclusión de «29.5 References» se tragaba 170 páginas de anexos. El documento gana
   100 secciones.
3. **Números de página con desfase variable** se quitan antes de unir líneas: «88» se pegaba a
   «Bibliography» y la lista no se excluía.
4. **Recorte del oráculo:** el título «1 …» tiene que ser el que anuncia el índice. Si el índice no
   lista un capítulo 1 (partes de E-HB-32-20 que continúan la numeración), no se recorta. La primera
   versión recortaba en una línea «1 …» perdida en la página 286 o 395 y descartaba casi todo el
   documento de la medida.
5. **Cierre de la bibliografía en el oráculo:** un título de primer nivel que salta de capítulo no
   cierra ni abre (las entradas «12 Journées…» y las celdas «300 References» lo parecían).
6. La limpieza de identificadores de marcador (`21BReferences`) pasó a `pdf_lines.py` y la usa
   también el oráculo.

## 2 · G3′: lo que queda

Los mismos dos barridos del 7b sobre `s18j`:
- (a) chunks que **empiezan** como una referencia: 9 (antes 11). Revisados los 9: ecuaciones
  numeradas `[8-43]`, entradas de glosario `[6]`, una tabla y prosa que abre citando `[RD-079]` o
  `[6]`. Ninguno es una lista.
- (b) chunks con 3 o más entradas con año: 46 chunks en 27 cláusulas (antes 71 en 29). Solo
  desaparecen las dos cláusulas que se perseguían: **E-HB-31-01 Part 5A 5.16.3 (18 chunks) y
  E-ST-10-04C Rev.1 K (7)**. Las 27 restantes son las ya clasificadas en el 7b.

**Residuales tolerados, ya en `ARCHITECTURE.md` §5:** Q-HB-30-03A A, C y D (3 chunks: título al revés
en la capa de texto) y E-HB-32-22A F (1 chunk: subtítulos del anexo F no detectados). No aparece
ningún caso nuevo de G3.

**Sigue dudoso (1 chunk):** E-HB-32-22A 7.1.1, la clave «Source [1]…[5]» de una tabla.

**Falso positivo de la regla (no es G3, es lo contrario).** En E-HB-20-05A, las cuatro cláusulas
numeradas «References of potted / Gaseous / Liquid / vacuum insulations» (5.2.1.11, 5.2.3.8,
5.2.4.4, 5.2.5.10) son **herencia de vuelo en prosa** («In space missions, gaseous insulations have
been used for: XSAR / SRTM HPA…»), no listas de obras. La regla acordada las excluye: 4 chunks de
texto citable menos. Sin iterar, como pide la decisión: límite conocido en `ARCHITECTURE.md` §5 e
issue `watch` **#81**.

## 3 · Recorte y cobertura

**Los 31 PDF.** Las secciones de la pasada coinciden con las del adaptador en limpio. Solo cambia la
Part 5A: 294 → 273 chunks. «Bibliografía» = palabras que excluye el adaptador / que saca el oráculo
del denominador.

| Documento | Fuente | Págs. | Cláusulas | Chunks | Tokens | >512 | Cobertura | Bibliografía (adaptador / oráculo) | Portada recortada |
|---|---|---|---|---|---|---|---|---|---|
| ECSS-E-ST-60-10C | outline | 57 | 81 | 134 | 26.766 | 3 | 96.7 % | 23 / 30 | sí |
| ECSS-E-HB-31-01 Part 10A | outline | 127 | 35 | 83 | 39.459 | 36 | 99.6 % | 819 / 881 | sí |
| ECSS-E-HB-31-01 Part 11A | outline | 48 | 87 | 79 | 14.779 | 2 | 97.0 % | 231 / 39 | sí |
| ECSS-E-HB-31-01 Part 12A | outline | 106 | 68 | 72 | 24.424 | 4 | 99.6 % | 907 / 983 | sí |
| ECSS-E-HB-31-01 Part 13A | outline | 489 | 262 | 455 | 191.190 | 104 | 99.5 % | 5.201 / 5.791 | sí |
| ECSS-E-HB-31-01 Part 14A | outline | 545 | 165 | 410 | 186.780 | 132 | 99.1 % | 7.674 / 8.563 | sí |
| ECSS-E-HB-31-01 Part 15A | outline | 136 | 101 | 145 | 52.659 | 19 | 98.6 % | 1.771 / 1.960 | sí |
| ECSS-E-HB-31-01 Part 16A | outline | 55 | 29 | 46 | 20.747 | 13 | 99.9 % | 409 / 469 | sí |
| ECSS-E-HB-31-01 Part 1A | outline | 126 | 81 | 72 | 20.162 | 6 | 98.9 % | 392 / 388 | sí |
| ECSS-E-HB-31-01 Part 2A | outline | 19 | 14 | 13 | 3.960 | 2 | 100.0 % | 802 / 897 | sí |
| ECSS-E-HB-31-01 Part 3A | outline | 144 | 57 | 50 | 17.113 | 8 | 97.0 % | 305 / 342 | sí |
| ECSS-E-HB-31-01 Part 4A | outline | 156 | 56 | 71 | 29.070 | 16 | 99.0 % | 1.240 / 1.381 | sí |
| ECSS-E-HB-31-01 Part 5A | outline | 398 | 118 | 273 | 117.973 | 95 | 98.0 % | 4.834 / 5.422 | sí |
| ECSS-E-HB-31-01 Part 6A | outline | 342 | 44 | 239 | 124.886 | 142 | 98.0 % | 4.057 / 4.455 | sí |
| ECSS-E-HB-31-01 Part 7A | outline | 324 | 67 | 197 | 90.776 | 81 | 98.5 % | 2.053 / 2.336 | sí |
| ECSS-E-HB-31-01 Part 8A | outline | 151 | 62 | 97 | 40.215 | 21 | 99.4 % | 2.361 / 2.635 | sí |
| ECSS-E-HB-31-01 Part 9A | outline | 90 | 38 | 64 | 26.290 | 17 | 99.6 % | 654 / 735 | sí |
| ECSS-E-HB-32-20 Part 1A | títulos | 535 | 753 | 625 | 173.023 | 24 | 99.4 % | 6.695 / 7.749 | sí |
| ECSS-E-HB-32-20 Part 2A | títulos | 434 | 923 | 699 | 146.183 | 11 | 98.7 % | 4.168 / 4.786 | no |
| ECSS-E-HB-32-20 Part 3A | títulos | 408 | 795 | 643 | 147.523 | 15 | 98.8 % | 6.460 / 7.556 | no |
| ECSS-E-HB-32-20 Part 4A | títulos | 462 | 1038 | 812 | 174.527 | 11 | 98.9 % | 7.833 / 9.326 | no |
| ECSS-E-HB-32-20 Part 5A | títulos | 435 | 899 | 683 | 154.642 | 12 | 98.3 % | 8.422 / 10.092 | no |
| ECSS-E-HB-32-20 Part 6A | títulos | 428 | 946 | 740 | 165.175 | 11 | 99.2 % | 9.212 / 10.786 | no |
| ECSS-E-HB-32-20 Part 7A | títulos | 462 | 1168 | 883 | 178.515 | 9 | 98.9 % | 11.649 / 13.369 | no |
| ECSS-E-HB-32-20 Part 8A | títulos | 118 | 2 | 169 | 72.409 | 61 | 98.8 % | 171 / 206 | sí |
| ECSS-E-HB-32-21A | outline | 461 | 1096 | 807 | 154.755 | 8 | 96.0 % | 8.043 / 5.923 | sí |
| ECSS-E-HB-32-22A | outline | 488 | 672 | 593 | 135.210 | 36 | 98.2 % | 2.730 / 3.084 | sí |
| ECSS-E-HB-32-24A | títulos | 463 | 408 | 609 | 233.519 | 97 | 98.3 % | 12.981 / 14.383 | sí |
| ECSS-E-HB-32-25A | títulos | 541 | 447 | 670 | 268.072 | 131 | 99.0 % | 2.014 / 2.245 | sí |
| ECSS-E-HB-32-26A | outline | 505 | 590 | 776 | 312.184 | 95 | 99.6 % | 5.349 / 5.874 | sí |
| ECSS-Q-HB-30-03A | títulos | 70 | 90 | 96 | 32.346 | 10 | 97.0 % | 1.695 / 1.640 | sí |

Las dos medidas de bibliografía no coinciden palabra a palabra (cuentan de forma distinta); las
diferencias de más peso son E-HB-32-21A (el oráculo saca menos: penaliza la cobertura) y E-HB-32-20
(saca más, ≈ 20 %).

**Los 5 Word sin recorte del brief 4** (`pdf_in_chunks`; antes = `s18f`):

| Documento | Antes | Parada (`s18h`) | Final (`s18j`) | Portada recortada |
|---|---|---|---|---|
| E-ST-70-01C | 86,6 % | 93,3 % | 93,3 % | ahora sí |
| Q-ST-70-16C | 84,8 % | 89,5 % | 89,5 % | sigue sin |
| E-HB-20-01A | 85,1 % | 84,6 % | 83,5 % | sigue sin |
| E-HB-50A | 94,1 % | 94,3 % | 94,3 % | ahora sí |
| E-HB-60A | 87,0 % | 93,9 % | 93,9 % | ahora sí |

E-HB-20-01A baja 1,1 puntos desde la parada. 0,9 vienen de las reglas nuevas del oráculo, medidas
sobre los mismos chunks, y 0,1 de excluir sus cinco «Bibliography for clause N». Su hueco grande
sigue siendo el de las tablas numéricas de 9.6 (7.680 palabras), que ya estaba.

**Los 171 Word:** mediana de `pdf_in_chunks` 92,2 % (`s18f`) → 93,3 %; 51 suben más de un punto y
solo E-HB-20-01A baja más de uno (85,1 → 83,5). Las dos bajadas de la parada quedan resueltas:
Q-ST-40-12C 93,4 %, E-HB-10-12A 97,9 %.

La tabla de los 202 está en `data/diagnostics/s18j/coverage202.csv`.

## 4 · Secciones excluidas por la regla

**Word, desde el 7b** (solo las que cambian chunks): «References» en E-HB-10-02A, 10-12A (7), 11A,
20-01A, 20-07A (2, una es el anexo A), 32-23A Rev.1 (14), Q-HB-80-01A, 80-02 Part 1A, 80-03A Rev.1 y
80-04A. Las secciones «Bibliography» ya se excluían desde el brief 6.

**Word, iteración final:**

| Documento | Qué | Chunks |
|---|---|---|
| E-HB-20-01A | «Bibliography for clause 4/5/6/8/9» (cláusulas 5.8, 6.4, 7.6, 9.8, 10.7) | −10 |
| E-HB-20-05A | «References of … insulations» (falso positivo, § 2) | −4 |
| E-ST-10-04C Rev.1 | Anexo K entero: párrafo «Bibliography» y su lista, tabla incluida | −16 |
| E-ST-20-07C Rev.2 | A.15: párrafo «Bibliography» y la tabla de documentos que lo sigue | −1, y 1 recortado |
| Q-ST-70-04C | E: párrafo «Bibliography» y la tabla que lo sigue | −1, y 1 recortado |

**PDF:**

| Documentos | Qué |
|---|---|
| E-HB-31-01 (16 partes con exclusiones) | «2 References» en cada parte; «Bibliography» final en todas. En la 5A, «Bibliography metalic materials» y «References composite materials» |
| E-HB-32-20 Parts 1A–7A | La cláusula «X.Y References» de cada capítulo, con sus subcláusulas (27 a 48 por parte) |
| E-HB-32-20 Part 8A, 32-21A, 32-22A, 32-25A, 32-26A | Cláusulas «References» numeradas, con subcláusulas |
| E-HB-32-24A | Una «References» sin número (7.383 palabras) y 17 cláusulas numeradas |
| Q-HB-30-03A | «References» sin número, 4 cláusulas numeradas y «Bibliography» |
| E-ST-60-10C | «Bibliography» |

## 5 · Totales del corpus completo (202 documentos) — entrada de S19

| Cifra | 202 documentos | De ellos, los 31 PDF |
|---|---|---|
| Chunks | 67.195 | 11.305 |
| Tokens a embeber | 10.997.753 | 3.375.332 |
| Coste de embeddings (0,02 USD/M) | 0,2200 USD | ≈ 0,068 USD |
| Chunks de más de 512 tokens | 2.396 | 1.232 |
| Chunks sobredimensionados | 24 | — |
| Requisitos (con identificador) | 31.341 (13.544) | 39 (0) |

Figuras: 4.973 ficheros (266,4 MB) de la ruta Word; las de la ruta PDF se registran sin fichero. El
peso varía entre pasadas: las 3.464 figuras WMF/EMF que LibreOffice convierte a PNG no salen idénticas
byte a byte (230,3 MB en `s18h`). Las que se copian tal cual sí salen idénticas.

## 6 · Lo que queda abierto

- **#81** (`watch`): el falso positivo de E-HB-20-05A.
- Los 4 residuales de G3 y los límites de la ruta PDF, en `ARCHITECTURE.md` §5.
- **#14** sigue abierta (`refs`).

## 7 · Brief 7: decisiones aceptadas, límites y outline

Veredicto del 7b: aceptadas las decisiones 2 a 8; la 1 (bibliografías citadas en PDF) quedó
corregida. Límites aceptados, ya en `ARCHITECTURE.md` §5: 33 marcadores de E-HB-32-22A sin texto, el
requisito de E-ST-60-10C 4.2.4.2.1 como prosa, ecuaciones y tablas como texto corrido, y E-HB-32-20
Part 8A con 2 cláusulas.

**Comparación con el outline.** «Sin hallar» = marcadores numerados que no aparecen en el texto;
«fuera del outline» = títulos del texto que el outline no trae; la última columna compara por título
cuando el outline no tiene números.

| Documento | Marcadores | Numerados | Sin hallar en el texto | Títulos del texto fuera del outline | Sin número: faltan / sobran |
|---|---|---|---|---|---|
| ECSS-E-ST-60-10C | 45 | 41 | 0 | 40 | — |
| ECSS-E-HB-31-01 Part 10A | 36 | 35 | 0 | 0 | — |
| ECSS-E-HB-31-01 Part 11A | 88 | 87 | 0 | 0 | — |
| ECSS-E-HB-31-01 Part 12A | 69 | 68 | 0 | 0 | — |
| ECSS-E-HB-31-01 Part 13A | 263 | 262 | 0 | 0 | — |
| ECSS-E-HB-31-01 Part 14A | 166 | 164 | 0 | 1 | — |
| ECSS-E-HB-31-01 Part 15A | 94 | 93 | 0 | 8 | — |
| ECSS-E-HB-31-01 Part 16A | 30 | 29 | 0 | 0 | — |
| ECSS-E-HB-31-01 Part 1A | 82 | 81 | 0 | 0 | — |
| ECSS-E-HB-31-01 Part 2A | 15 | 14 | 0 | 0 | — |
| ECSS-E-HB-31-01 Part 3A | 58 | 56 | 0 | 1 | — |
| ECSS-E-HB-31-01 Part 4A | 57 | 56 | 0 | 0 | — |
| ECSS-E-HB-31-01 Part 5A | 119 | 116 | 0 | 2 | — |
| ECSS-E-HB-31-01 Part 6A | 42 | 41 | 0 | 3 | — |
| ECSS-E-HB-31-01 Part 7A | 68 | 67 | 0 | 0 | — |
| ECSS-E-HB-31-01 Part 8A | 63 | 62 | 0 | 0 | — |
| ECSS-E-HB-31-01 Part 9A | 39 | 38 | 0 | 0 | — |
| ECSS-E-HB-32-20 Part 1A | 0 | 0 | 0 | — | — |
| ECSS-E-HB-32-20 Part 2A | 0 | 0 | 0 | — | — |
| ECSS-E-HB-32-20 Part 3A | 0 | 0 | 0 | — | — |
| ECSS-E-HB-32-20 Part 4A | 0 | 0 | 0 | — | — |
| ECSS-E-HB-32-20 Part 5A | 0 | 0 | 0 | — | — |
| ECSS-E-HB-32-20 Part 6A | 0 | 0 | 0 | — | — |
| ECSS-E-HB-32-20 Part 7A | 0 | 0 | 0 | — | — |
| ECSS-E-HB-32-20 Part 8A | 4 | 0 | 0 | — | 4 / 2 |
| ECSS-E-HB-32-21A | 1097 | 1096 | 0 | 0 | — |
| ECSS-E-HB-32-22A | 611 | 605 | 33 | 100 | — |
| ECSS-E-HB-32-24A | 462 | 0 | 0 | — | 31 / 14 |
| ECSS-E-HB-32-25A | 0 | 0 | 0 | — | — |
| ECSS-E-HB-32-26A | 589 | 574 | 0 | 16 | — |
| ECSS-Q-HB-30-03A | 0 | 0 | 0 | — | — |

## 8 · Muestra manual del brief 7 (validaciones 3 y 4, G3)

Cada cláusula, contra la página renderizada.

| # | Documento y cláusula | Páginas | Título | Inicio y fin | Texto |
|---|---|---|---|---|---|
| 1 | E-ST-60-10C 4.1.2 | 17 | ok | ok | ok; 1 requisito |
| 2 | E-ST-60-10C 4.2.4.2.1 | 22–23 | ok | ok | ecuaciones ilegibles; el requisito `a.` queda como prosa |
| 3 | E-ST-60-10C 5.2.1.3 | 26 | ok | ok | ok; 1 requisito |
| 4 | E-ST-60-10C A.1.2 | 31–33 | ok | ok | ok |
| 5 | E-HB-31-01 Part 5A 5.2.2 | 193–195 | ok | ok | tabla como texto corrido |
| 6 | E-HB-31-01 Part 5A 5.8.1 | 324–326 | ok | ok | tabla como texto corrido |
| 7 | E-HB-31-01 Part 5A 5.13.2.4 | 363–364 | ok | ok | ok |
| 8 | E-HB-32-25A 4.1.4.2 | 28–29 | ok | ok | ok; figuras sin fichero |
| 9 | E-HB-32-25A 7.4.3.2 | 51–57 | ok | ok | ok en las páginas 51 y 57; las intermedias no se miraron |
| 10 | E-HB-32-25A 8.2.6.2 | 86–90 | ok | ok | ecuaciones y tabla como texto; páginas intermedias sin mirar |

La nota del brief pedía 3 cláusulas de E-HB-32-25A y 3 de una parte de E-HB-31-01 (usé la 5A).

**Requisitos de E-ST-60-10C:** 4.2.4.1, 1 a mano y 1 extraído; 5.2.4, 4 y 4.

Las 10 cláusulas salen **idénticas** tras el 7b (título, página, párrafos y requisitos): la muestra sigue valiendo. E-ST-60-10C sigue en 39 requisitos.
