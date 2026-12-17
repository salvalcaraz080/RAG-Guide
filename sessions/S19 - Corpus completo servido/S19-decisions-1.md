# S19 · Decisiones del brief 1 — Troceo final e higiene

**Rama:** `s19-corpus-servido`. **Coste LLM real: 0 USD** (sin embeber, sin generar).
**Pasada:** `data/diagnostics/s19a` (`full_pass`, 202 documentos, 0 fallos de parseo), sin promover.
**Referencia:** `data/diagnostics/s18j` (67.195 chunks).
**Medición:** `scripts/archive/s19_chunk_guards.py` → `data/diagnostics/s19a/guards.json`.

## Resultado de las guardas

| Guarda | Resultado |
|---|---|
| G0 · Contrato intacto | **Pasa.** Ver abajo |
| G1 · Conservación | **Pasa.** 0 diferencias no declaradas; 0 fugas; 0 ids repetidos |
| G2 · Ventana | **Pasa.** 14 chunks sobre 512: 11 requisitos y 3 términos, los 14 `oversized` |
| G3 · Filas enteras | **Pasa.** 0 cortes dentro de fila salvo 35 filas que solas superan la ventana |
| G4 · Evidencia | **Pasa.** 683 de 683 citas en un solo chunk |
| G5 · Títulos | **Falla** en «ningún otro documento baja». Q-ST-80C pasa de 0,42 a 1,00 |

Por la regla de parada, **G5 no se itera**: se reporta abajo. El commit cierra #15 y **no** #14.

### G0 · Contrato intacto

| | Antes | Después |
|---|---|---|
| `data/raw/` (202 ficheros) | `109c7553295b5fa2` | `109c7553295b5fa2` |
| `data/processed/` (32 ficheros, digest de contenido) | `ec478b09acbc24f3` | `ec478b09acbc24f3` |
| `input_fingerprint` servido | `ab3fce8b5cb1a0d4` | `ab3fce8b5cb1a0d4` |
| `corpus/manifest.yaml` | blob `a7e10980…` | sin cambios en git |
| Base | no se ha ejecutado ninguna carga; Docker estaba parado | — |

### G1 · Conservación

Comparación por serie (documento, cláusula, ancla), con el solape quitado de cada trozo y sin
espacios ni puntos: un corte consume su separador (`\n\n`, `\n`, `. ` o espacio). Igualdad, no
cobertura.

| Clase | Series |
|---|---|
| Iguales | 36.982 |
| Declarada · «: » inicial: el pie de anexo gana su etiqueta («Table B-1: …») | 580 |
| Declarada · marcador de figura cuyo pie cambia por la misma causa | 11 |
| No declaradas | **0** |

- **Marcadores retirados:** 832 chunks de `s18j` (247 `no_content`, 534 `withdrawn`, 51 `bare_dash`).
  En `s19a` no queda ninguno.
- **Marcadores nuevos del predicado** (3, decisión validada): `ECSS-E-HB-10-03A#4.4.3::r3`
  («Deleted requirement.»), `ECSS-E-ST-20-08C#6.4.3.15.3::ECSS-E-ST-20-08_0090378` y
  `ECSS-Q-ST-60C#4.6.4::ECSS-Q-ST-60_0480501` (`<deleted>`).
- **Requisito que se conserva por el predicado estrechado** (1, decisión validada):
  `ECSS-Q-ST-30-11C#6.17.1::ECSS-Q-ST-30-11_0140075`, una marca `<<first sentence … deleted …>>`
  seguida de texto normativo. La regla anterior, la de la carga servida, lo habría descartado
  entero. No está entre los 26 servidos.
- **Fuga `processed → chunks`:** 0 sobre 30.737.003 caracteres; 12.754 caracteres de marcadores
  excluidos con motivo (`non_citable:*`). Ids: 69.157 únicos.
- **Consecuencia del «: » en las figuras:** el pie de anexo de tabla, ya con etiqueta, cae bajo la
  regla documentada «nunca un pie de tabla». Así, **200 marcadores de figura pierden un pie que era
  de tabla**: 171 en Q-ST-70-54C F.1.2 (imágenes dentro de una tabla) y 18 en E-HB-60-10A. Otros 432
  ganan la etiqueta. El texto del pie sigue en el cuerpo de su cláusula. Queda como límite en
  ARCHITECTURE §7, con referencia a #17.

### G2 · Ventana

Los 14 chunks por encima de 512 tokens reales son 11 requisitos y 3 términos de glosario, todos
`oversized`. Ninguna sección, nota ni tabla supera la ventana. 0 chunks marcados dentro de la
ventana, y 0 discrepancias al recontar con el tokenizador una muestra de 2.000.

### G3 · Filas enteras

Se comprobaron 5.181 trozos de tabla contra las filas reconstruidas de `row_starts`: 0 violaciones.
**35 filas** se parten, y cada una supera la ventana por sí sola.

### G4 · Evidencia

| | Citas | En un chunk | Solo partidas | Ausentes |
|---|---|---|---|---|
| Golden set, `s18j` | 683 | 683 | 0 | 0 |
| Golden set, `s19a` | 683 | **683** | 0 | 0 |
| `graph_targets.json` (evidence + link), `s18j` | 77 | 74 | 0 | 3 |
| `graph_targets.json`, `s19a` | 77 | 74 | **0** | 3 |

Las 3 ausentes ya lo eran en `s18j` y el troceo no las causa: `q20-g1`, `q20-g2` y `q21-g1`, todas
`link_quote`. Son filas de una matriz de adaptación (tailoring) que vive en una tabla de anexo,
mientras que la anotación las sitúa en la cláusula del cuerpo (5.5.3.2 de E-ST-40C; 6.3.5.1 y 5.7.1
de Q-ST-80C). Es para el brief 3.

### G5 · Títulos — falla, sin iterar

- **Q-ST-80C:** de 0,4222 a **1,00** de chunks con `section_title`.
- **Bajan tres documentos**, sin que ninguna cláusula pierda su título (0 en los tres):

| Documento | Antes | Después | Causa |
|---|---|---|---|
| E-HB-31-01 Part 6A | 0,8619 | 0,8175 | §5.5, sin título, pasa de 33 a 77 chunks |
| E-HB-32-20 Part 1A | 0,9952 | 0,9935 | §11, sin título, pasa de 2 a 4 chunks |
| E-HB-32-25A | 0,9537 | 0,9459 | §0.01, sin título, pasa de 31 a 41 chunks |

La guarda mide la proporción de chunks, y el tokenizador real da más trozos a esas cláusulas, que ya
no tenían título (texto denso y numérico: más tokens por carácter). La regla nueva solo añade
títulos. Pide al chat una de dos: aceptar G5 medida por cláusula (0 cláusulas pierden título en los
202) y cerrar #14, o mantenerla como está.

## Antes y después por tipo de chunk

Tokens reales de `embed_text` (cabecera incluida), contados con `cl100k_base` en las dos pasadas.

| Ancla | Chunks antes | después | Tokens antes | después | > 512 antes | después |
|---|---|---|---|---|---|---|
| requirement | 31.341 | 30.810 | 2.313.771 | 2.288.572 | 11 | 11 |
| section | 22.633 | 24.502 | 5.756.519 | 5.938.003 | 2.440 | 0 |
| note | 5.444 | 5.505 | 578.071 | 584.096 | 50 | 0 |
| table | 4.618 | 5.181 | 1.541.780 | 1.465.613 | 1.151 | 0 |
| glossary_term | 3.159 | 3.159 | 246.227 | 246.227 | 3 | 3 |
| **total** | **67.195** | **69.157** | **10.436.368** | **10.522.511** | **3.655** | **14** |

Las tablas bajan de tokens aunque suben de chunks porque ya no llevan solape. `s18j` estimaba
10.997.753 tokens con caracteres / 4.

**Coste de embeber `s19a`:** 10.522.511 tokens × 0,02 USD/M = **0,2105 USD**.

## Anexos que cambian de autoridad

**Ninguno: 0 documentos y 0 chunks.** La regla «(informative) en el título ⇒ secciones
informativas» ya se cumplía (`_split_annex_title` en los `Annex1`, y el PDF igual). En `s18j` no
hay ningún chunk normativo bajo un anexo informativo, y entre `s18j` y `s19a` ningún anexo cambia de
autoridad. No se tocó código.

## «: » inicial

De **111 a 7** chunks. La causa eran los pies con estilo `Caption:Annex Table/Figure`, que se
numeran desde la lista del estilo (`Table %1-%2`): Word imprime la etiqueta y el texto empieza en
«:». Hay 917 en los Word, todos con «:», y el parser ahora antepone la etiqueta.

Hay otros 101 pies numerados por lista que no empiezan por «:» (sobre todo E-ST-70-41C y
Q-HB-80-02 Part 1A). Se dejan como los escribe el documento.

Los 7 que quedan no nacen de un pie: notas al pie de tabla sin su símbolo (E-HB-31-01 Part 8A),
fórmulas (E-HB-32-26A), una tabla cuya primera fila es un pie sin etiqueta (E-HB-60-10A B.5.5, 2
trozos), un párrafo de E-HB-32-20 Part 6A, uno de Q-HB-80-02 Part 1A y un `graphic` de
Q-ST-70-61C F.4.

## Mediciones sin reparar

### Q-ST-70-40C contra el PDF (72 %)

En `s19a` la cobertura es la misma que en `s18j`: `pdf_in_chunks` 0,7229 y `chunks_in_pdf` 0,9599.
De las 6.145 palabras del PDF quedan sin cubrir 1.629.

| Causa | Palabras |
|---|---|
| **Texto en imágenes: Tabla 10-1** (§10.4, cuatro EMF sin texto extraíble) | 1.087 |
| **Texto en un diagrama: Figura 4-1** (§4.1, Visio) | 278 |
| Tramos cortos (< 4 palabras) | 111 |
| Otra prosa (A.2.1, §2, §3.2) | ~66 |
| Numérico | 36 |
| Tabla de referencias | 29 |
| Reordenado (glosario de §3.3) | 22 |

Las tres cláusulas que más pierden son **§10.4 (1.087), §4.1 (278) y §A.2.1 (42)**. No es pérdida
real del parser: el 84 % de lo que falta es texto dentro de imágenes y diagramas. Sin esas dos
figuras, la cobertura sería de ~95,6 %.

**Propuesta para la puerta del brief 2:** se mantiene el suelo del 80 % para Word, y Q-ST-70-40C
entra como excepción con su causa escrita («Tabla 10-1 como cuatro EMF y Figura 4-1 Visio: texto en
imágenes»). Según `s18j/coverage202.csv`, es el único documento Word por debajo del 80 %; el
siguiente está en el 81 %.

### Textos repetidos dentro de un documento

En `s18j`, **2.113** chunks repiten el texto citable de otro del mismo documento (contando los que
sobran de cada grupo). En `s19a` son **1.526**: los 590 marcadores desaparecen.

| Causa (`s18j`) | Repeticiones |
|---|---|
| El mismo texto de requisito en varias cláusulas (plantillas de DRD) | 850 |
| Marcadores no citables (ya fuera en `s19a`) | 590 |
| La misma nota en varias cláusulas | 194 |
| La misma prosa de sección en varias cláusulas | 171 |
| El mismo texto como requisito y como sección | 148 |
| La misma tabla en varias cláusulas | 135 |
| Repetidos dentro de la misma cláusula (tabla 9, requisito 6, nota 5) | 20 |
| El mismo término de glosario | 5 |

Cinco ejemplos:

1. E-ST-10-02C A.2.1, B.2.1, C.2.1, D.2.1… (6 copias): «Open issues, assumptions and constraints
   relevant to this document shall be stated and described.» Es el mismo requisito de plantilla en
   cada DRD.
2. Q-ST-20-30C, 37 copias en 6.16.2.1.x: «[Not applicable]».
3. E-ST-10-02C 5.2.8.1–5.3.2.1 (8 copias): la nota «See ECSS-E-ST-10 Table A-1 for review
   deliverables.»
4. E-HB-10-03A 4.4.3, 4.6.2… (5 copias): «No specific guidelines for this requirement.»
5. E-HB-50A A.1.2.2 y B.1.2.2: la tabla «Symbol | Meaning / M | mandatory / O | optional».

Salvo los marcadores, es contenido real repetido por el propio documento: la cita apunta a cláusulas
distintas. No se repara.

## Anotado para el brief 2, sin arreglar

- **Pies de tabla o figura retirados que sobreviven:** el predicado no los reconoce porque llevan la
  etiqueta delante. En `s19a` hay **21** chunks hechos solo de pies como «Table 53: <<deleted…>>» (el
  chat contaba 15; la diferencia son variantes como «Table 4–1:» o «Table 41 <<deleted>>» sin dos
  puntos): E-ST-20C (4), Q-ST-70-12C (6), Q-ST-60-13C (4), E-ST-32-01C (3), E-ST-20-07C, E-ST-20-08C,
  E-ST-33-11C y Q-ST-30-11C. Lista completa con `guards.json` y la expresión de la medición.
- **Pies de tabla bajo imágenes** (G1): los 200 marcadores de figura que se quedan sin pie, para #17.

## Lo que se decidió en código, dentro del brief

- **Tokenizador sin red:** el vocabulario `cl100k_base.tiktoken` (1,7 MB) va al repo en
  `corpus/vocab/`, con su sha256 comprobado al cargar y `-text` en `.gitattributes` para que el
  autocrlf de Windows no lo altere. `tiktoken` pasa a dependencia directa.
- **Filas de tabla:** el aplanado no cambia; `Table.row_starts` guarda dónde empieza cada fila, porque
  una celda puede llevar saltos de línea. Sin `row_starts` (un JSON anterior), cada línea es una
  fila.
- **Solape:** como máximo 61 tokens, desde el principio de una palabra del trozo anterior. El de
  `s18j` cortaba a 244 caracteres, a menudo a mitad de palabra; de ahí salían parte de los «: »
  iniciales.
- **Marcadores en `chunk_all`:** la unidad entera (requisito, sección, nota, término o tabla) se
  descarta antes de crear el chunk y cuenta en la cobertura; un requisito descartado consume su
  ordinal, así que los ids de sus vecinos no se mueven. El predicado vive en `corpus/markers.py`,
  que se añade a la imagen porque la carga lo importa. El oráculo de la carga sigue igual.
- **`chunk_id`:** sin cambios de esquema; se quita el TODO y el ordinal posicional queda documentado.
- **TODO a límites conocidos** (ARCHITECTURE §5): números de cláusula repetidos, marcadores de lista
  literales y «Nomenclature» de E-ST-70-41C.
- **Título de tabla:** el parser no lo tiene, así que no entra en la cabecera.
- **`full_pass`:** «sobre 512» usa `token_count`, la misma definición que `oversized`.

## Qué queda parado

- **#14:** abierta por G5 (arriba), a la espera del chat.
- **Brief 2:** espera al veredicto del chat y a que Salva pase el manifiesto de 26 a 202.
