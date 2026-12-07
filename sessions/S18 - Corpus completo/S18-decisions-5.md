# S18 · Decisions 5 — Alarma inversa: texto en los chunks que el PDF publicado no contiene

**PARADA (G2 y P1). La reparación no está commiteada.** (1) **P1:** H2 afecta a chunks del corpus vivo: **Q-ST-80C Rev.2, 21 requisitos y 1 nota** (`w:moveFrom`: el «Expected output» se servía dos veces; requisitos `5.2.7.2`, `5.7.2.3`, `6.2.2.3`, `6.2.2.7`, `6.2.2.10`, `6.2.3.4`, `6.2.5.1`, `6.2.5.4`, `6.2.6.1`, `6.2.6.9`, `6.2.7.4`, `6.2.7.5`, `6.3.2.4`, `6.3.4.2`, `6.3.5.1`, `6.3.5.18`, `6.3.8.1`, `6.3.9.1`, `6.3.9.7`, `7.1.4`, `7.1.8`, y la nota `5.2.1.5`), **E-ST-40C Rev.1, la nota `B.2.1`** (misma causa) y **M-ST-40C Rev.1, 8 chunks de tabla de `L.6`** (definiciones tachadas, es decir borradas por el documento, servidas como texto citable). (2) **G2 falla** en 5 documentos reparados por tachado: el % del PDF en los chunks baja más de 0,5 puntos (E-AS-50-23C Rev.1 −13,5, E-AS-50-24C −2,2, E-AS-50-25C −3,0, M-ST-40C −0,6, U-AS-10C −0,5) y, en 6 documentos más, el % de chunks en el PDF no sube. No se itera: el porqué de cada caso está en §4. Esperando la decisión del chat.

Rama `s18-corpus-completo`, sobre `5db1cf9`. **Coste LLM real: 0 USD.** Sin red. Medición en
`data/diagnostics/s18d/`. Avanza #14.

## Declaración previa de los documentos que pueden cambiar (escrita antes de la pasada `s18d`)

Barridos sobre los 171 DOCX de `parse_ready/` (no solo los 5), hechos **antes** de tocar el código y
antes de medir `s18d`:

| Causa | Qué se barrió | Documentos |
|---|---|---|
| **H3** cabecera combinada que etiqueta cada columna que cubre | tablas aplanadas con fila de cabecera declarada y una cabecera que cubre ≥ 2 columnas con valor en la misma fila: 46 documentos, 43.384 palabras de etiqueta repetida | E-HB-10-02A, E-HB-10-12A, E-HB-32-23A Rev.1, E-HB-40-01A, E-HB-50A, E-HB-60-10A, E-ST-10-03C Rev.1, E-ST-20-01C, E-ST-20-08C Rev.2, E-ST-20-21C, E-ST-20-40C, E-ST-20C Rev.2, E-ST-31C, E-ST-32-10C Rev.2 Corr.1, E-ST-32C Rev.1, E-ST-33-11C Rev.1, E-ST-35-10C, E-ST-40-07C Rev.1, E-ST-50-11C, E-ST-50-13C, E-ST-50-15C, E-ST-70-31C, E-ST-70-41C, E-ST-70C, M-ST-10C Rev.1, Q-HB-80-02 Part 1A, Q-HB-80-02 Part 2A, Q-HB-80-04A, Q-ST-10C Rev.1, Q-ST-20-08C, Q-ST-20-10C, Q-ST-20C Rev.2, Q-ST-30-02C, Q-ST-40C Rev.1, Q-ST-60-13C Rev.2, Q-ST-60-15C Rev.1, Q-ST-60C Rev.4, Q-ST-70-16C, Q-ST-70-26C Rev.1 Corr.1, Q-ST-70-39C, Q-ST-70-60C Rev.1, Q-ST-70-61C, Q-ST-70C Rev.2, Q-ST-80C Rev.2, S-ST-00-02C (+ los de H2) |
| **H2** texto movido (`w:moveFrom`) servido en su sitio de origen | párrafos con `w:t` dentro de `w:moveFrom`: 367 palabras | E-ST-20-08C Rev.2, **E-ST-40C Rev.1**, Q-ST-60C Rev.4, **Q-ST-80C Rev.2** |
| **H2** párrafo entero tachado (`w:strike`/`w:dstrike`) | todo el texto del párrafo tachado: 21 párrafos, 622 palabras | E-AS-50-23C Rev.1, E-AS-50-24C Rev.1, E-AS-50-25C Rev.1, E-AS-50-26C, **M-ST-40C Rev.1**, U-AS-10C Rev.2 |

**Lista declarada: 53 documentos** (unión de las tres causas). En negrita, los vivos. Cualquier chunk
que cambie fuera de ella hace parar (G1).

## 1 · Diagnóstico: reparto del exceso en los 5 documentos

Palabras de los chunks que ningún shingle del PDF cubre, repartidas **cada una a una sola causa**
(`corpus.diagnostics.inverse_alarm`; el orden de asignación es el de las columnas):

| Documento | Palabras de chunk | Sin cubrir | H3 etiqueta repetida | Etiqueta por celda (diseño) | Entre chunks (H4) | Otro orden | **Ausentes del PDF** |
|---|---|---|---|---|---|---|---|
| E-ST-20C Rev.2 | 68.343 | 32.140 | 22.544 | 5.292 | 3.594 | 669 | **41** |
| E-AS-50-25C Rev.1 | 3.888 | 1.143 | 0 | 779 | 267 | 78 | **19** |
| Q-ST-10C Rev.1 (vivo) | 8.687 | 3.514 | 2.137 | 328 | 873 | 158 | **18** |
| E-ST-10-02C Rev.1 (vivo) | 15.630 | 4.721 | 0 | 2.974 | 1.648 | 82 | **17** |
| E-ST-20-20C | 13.878 | 2.729 | 0 | 1.244 | 1.289 | 165 | **31** |

**Conclusión del diagnóstico: no hay texto en los chunks que el PDF publicado no contenga.** Lo que
el oráculo llamaba «alarma inversa» es, en más del 99 %, **cómo se linealizan las tablas**: la
etiqueta de columna se escribe delante de cada celda (`Verification: SRR. Inclusive requirements: X.
…`) y, cuando la cabecera abarca varias columnas, se escribe una vez por columna. Las palabras que el
PDF no tiene en absoluto son 17–41 por documento (0,1 %): números sueltos y alguna sigla.

### Hipótesis preregistradas

| H | Resultado |
|---|---|
| **H1** revisión distinta | **Descartada.** El año de copyright del DOCX coincide con el de la fecha de publicación del PDF en los 5 (2022, 2023, 2016, 2018, 2016), con mismo número y revisión, y las palabras ausentes del PDF son ≤ 41; otra edición daría miles. No se pudo comparar el change log: el DOCX no trae la fecha completa. Revisión en `data/raw/` frente a la de ecss.nl: no consultada (sin red) |
| **H2** control de cambios | El texto borrado con control de cambios (`w:delText`) **sí se excluye bien**: 80.958 palabras fuera de los chunks en el corpus. **Dos fugas reales**: `w:moveFrom` (367 palabras, 4 documentos) y párrafos enteros tachados (21 párrafos, 622 palabras, 6 documentos). No explican el exceso de los 5 documentos (en ellos, 164 palabras tachadas en E-AS-50-25C y 0 `moveFrom`), pero sí son texto servido indebidamente, y están en 3 documentos vivos (P1, arriba) |
| **H3** duplicación por celdas combinadas | **Causa principal**: 19.676 palabras de etiqueta repetida en E-ST-20C (de 32.140 sin cubrir) y 1.912 en Q-ST-10C (de 3.514); 43.384 palabras en 46 documentos |
| **H4** duplicación entre chunks | 267–3.594 palabras por documento. **Fuente o diseño**: filas casi idénticas de matrices de tailoring (`Space system: X` en cada fila), dos tablas parecidas en cláusulas distintas (E-ST-20-20C `3.2.29::t0` y `::t2`) y el solape deliberado entre sub-chunks de una sección. No se repara |
| **H5** capa de texto del PDF incompleta | **Descartada.** 0 páginas sin texto en los 5 |
| **H6** contenido oculto o condicional | **Descartada.** 0 palabras en `w:vanish` y 0 en `mc:Fallback` en los 171 DOCX |
| Sin repartir (nueva) | **Etiqueta por celda** (`Label: valor`): así se aplanan las tablas con cabecera declarada. 779–5.292 palabras. Es diseño, no defecto; solo el troceo de tablas de S19 (#15) lo cambiaría |

E-ST-10-02C y E-ST-20-20C **no se reparan** (sin cabecera combinada): su exceso es etiqueta por celda y
repetición del propio fuente; siguen con la alarma inversa.

## 2 · Reparaciones hechas (en el árbol de trabajo, sin commit)

1. **H3** (`corpus/tables.py`, `flatten`): una cabecera que abarca varias columnas etiqueta su fila
   una vez, con los valores de las columnas que cubre (`Space types: A | A | NA`), no una vez por
   columna. 46 documentos declarados.
2. **H2, `w:moveFrom`** (`corpus/docx_text.py`): el texto movido se excluye de su sitio de origen,
   como el borrado; un párrafo que solo se movió ya no consume número de lista. 4 documentos.
3. **H2, párrafo entero tachado** (`corpus/docx_text.py`): un párrafo cuyas palabras están todas
   tachadas se lee como vacío; el tachado dentro de un párrafo con otro texto se conserva (es una
   edición de palabras, cuyo sentido depende del contexto). 6 documentos.

Con tests en `test_tables.py`, `test_accepted_text_edits.py` y `test_inverse_alarm.py`; `ruff` limpio.

## 3 · Resultado de las guardas

| Guarda | Resultado |
|---|---|
| **G0** contrato intacto | `corpus/manifest.yaml`, `data/processed/` y la huella `ab3fce8b5cb1a0d4` sin tocar. `data/raw/`: el brief no escribe ahí y no se ha recalculado el hash combinado `56ff8ec276255598` (el recálculo cuesta ~10 minutos y queda para cuando el chat decida el commit). **Cumplida salvo esa re-verificación** |
| **G1** solo cambia lo declarado | **Cumplida.** Cambian chunks en **50 documentos**, todos de la lista de 53; los 3 declarados que no cambiaron son E-HB-40-01A, E-ST-20-21C y E-ST-50-15C (el barrido sobrestima). 0 añadidos, **242 quitados** y 494 modificados. Total 56.013 → **55.771 chunks** |
| **G2** el oráculo mejora donde se repara | **FALLA** (§4) |

### Dónde mejora el oráculo

| Documento | Palabras de chunk | % PDF en chunks | % chunks en PDF |
|---|---|---|---|
| E-ST-20C Rev.2 | 68.343 → 46.269 | 93,5 → 94,5 | **40,6 → 80,3** |
| Q-ST-10C Rev.1 (vivo) | 8.687 → 6.512 | 89,8 → 94,7 | **62,0 → 91,3** |
| Q-ST-60-13C Rev.2 | — | 89,3 → 94,3 | 77,6 → 88,0 |
| E-HB-10-02A | — | 92,4 → 94,8 | 80,0 → 89,9 |
| E-ST-20-01C | — | 90,7 → 92,8 | 82,8 → 91,4 |
| E-ST-32-10C Rev.2 Corr.1 | — | 89,2 → 91,7 | 84,0 → 91,3 |
| E-AS-50-25C Rev.1 (tachado) | 3.888 → 3.638 | 93,3 → **90,3** | 68,3 → 68,7 (sigue en alarma) |
| E-ST-10-02C Rev.1 (vivo, sin reparar) | sin cambio | 90,8 | 71,9 |
| E-ST-20-20C (sin reparar) | sin cambio | 85,2 | 72,2 |

Las alarmas inversas bajan de **5 a 3** (E-AS-50-25C, E-ST-10-02C y E-ST-20-20C).

## 4 · Por qué falla G2, caso por caso (no se itera)

**A · `pdf_in_chunks` baja más de 0,5 puntos, la parada «se habría quitado texto real»: 5 documentos,
todos por el párrafo tachado.** El texto tachado **sí está en el PDF** (se imprime tachado y su capa
de texto lo contiene); quitarlo de los chunks lo saca de la cobertura. Palabras cubiertas por el PDF
que se pierden: E-AS-50-23C −203 (87,2 → 73,7 %), E-AS-50-24C −109 (95,0 → 92,8), E-AS-50-25C −158
(93,3 → 90,3), M-ST-40C −294 (91,8 → 91,2; con H3 en la misma tabla), U-AS-10C −33 (98,7 → 98,2). Es
texto real del PDF, pero **borrado por el propio documento**: en M-ST-40C, definiciones de `L.6`; en
las adopciones E-AS, la columna «texto del documento original CCSDS (tachado lo borrado)». Decidir si
se cita como del estándar el texto que el estándar muestra borrado es del chat; el oráculo no puede,
porque ve el texto y no el tachado.

**B · `chunks_in_pdf` no sube: 6 documentos más, y es aritmética, no pérdida.** Todos pierden
**palabras cubiertas por el PDF**, no texto nuevo:
- `w:moveFrom` (E-ST-40C −58, Q-ST-80C −212 palabras cubiertas; 80,8 → 80,7 % en Q-ST-80C y 89,4 → 89,4
  en E-ST-40C): se quitó una **segunda copia** de un texto que el PDF contiene una vez. Las dos copias
  estaban cubiertas, así que el cociente baja un poco. Mejora lo que importa (el chunk deja de decir
  dos veces «Expected output») y no puede subir el %.
- H3 (E-ST-10-03C −7.317 palabras cubiertas, 88,9 → 85,6 %; Q-ST-70-60C −50; S-ST-00-02C −94): la
  etiqueta repetida que se quita **estaba cubierta** por el PDF (probablemente porque su capa de
  texto repite la cabecera al trazar esas tablas; no verificado). El chunk no pierde valores de celda.
- E-AS-50-26C (tachado, −51 cubiertas): caso A con efecto menor.

La guarda, tal como está escrita, no distingue «quité texto real» de «quité una copia cubierta». Para
el chat: medir G2 sobre **palabras únicas** del PDF presentes en los chunks, y tratar el tachado como
decisión de producto aparte.

## 5 · Cuántos de los 26 vivos cambian

**15 de 26** (0 añadidos, 54 quitados, 182 modificados): E-ST-70-31C 47 modificados, E-ST-70-41C 3
quitados y 43 modificados, E-ST-10-03C 33 quitados y 28 modificados, Q-ST-80C 22, Q-ST-40C 3 y 10,
Q-ST-10C 7 y 7, M-ST-40C 1 y 7, Q-HB-80-04A 4 y 5, Q-ST-30-02C 5, Q-HB-80-02 Part 1A 2 y 3, E-ST-40C 1,
E-ST-40-07C 1, M-ST-10C 1 y 1, Q-ST-20C 1, Q-HB-80-02 Part 2A 1. De ellos: 159 chunks de tabla
modificados y 54 de tabla quitados (sin etiquetas repetidas, las tablas caben en menos sub-chunks),
más **21 requisitos y 2 notas** modificados por H2. Es un anticipo del diff de re-embebido de S19, que
de todas formas re-embebe todo.

## 6 · Qué necesito del chat
1. **Tachado** (caso A): ¿el texto de un párrafo enteramente tachado entra en el texto citable? Si no
   entra, se reescribe G2; si entra, se revierte solo esa parte (`accepted_text`), y E-AS-50-23C,
   -24C, -25C, -26C, M-ST-40C y U-AS-10C vuelven a su estado de `s18c`.
2. **`moveFrom` y H3** (caso B): propongo aceptarlos con G2 medido por palabras únicas. El `moveFrom`
   quita el «Expected output» duplicado de 21 requisitos vivos de Q-ST-80C.
3. **Alarmas inversas que quedan** (E-ST-10-02C, E-ST-20-20C, E-AS-50-25C): etiqueta por celda y
   repetición del propio fuente; nada que reparar fuera del troceo de tablas (S19, #15).
4. **Nada de esto está commiteado.** Si el chat lo decide, el commit sería `fix: …`, `refs #14`, con
   `CHANGELOG.md`; quedan pendientes el CHANGELOG y el punto 1.
