# S18 · Decisions 6 — Ecuaciones y figuras (#78) y bibliografías

**PARADA (G4). Nada commiteado del brief 6.** G4 («en ningún documento baja `pdf_in_chunks_distinct`,
salvo bibliografías») falla en **3 documentos sin bibliografía**: E-ST-50-14C −0,09 puntos, E-ST-32-03C
−0,05, E-ST-32-11C −0,03. La causa está medida (§4) y es el propio LaTeX. G0, G1, G2 se cumplen; G3
(12 ecuaciones) sale 11 equivalentes y 1 ilegible en la captura. No se itera. Ver §6.

Rama `s18-corpus-completo`, sobre `e5adfe3` (remate del 5b, ya commiteado y empujado). **Coste LLM real:
0 USD.** Sin red. Medición en `data/diagnostics/s18f/`, línea base `s18e`. Avanza #14; **#78 no se cierra**.
Issue `watch` abierta: **#79** (cuadros de texto y texto de diagramas).

## 0 · Remate del 5b (commit `e5adfe3`)

Opción (a): `strip_system_marks` quita de los chunks, antes de hacer shingles, `[deleted:`, `[Equation
(image): …]`, `[Figure …]` y los `$`/`$$`, con test. G2′ rehecha sobre `s18e`: ningún documento baja más
de 0,5 puntos (E-AS-50-24C 81,1 → 80,7; U-AS-10C 86,1 → 85,8). Los marcadores se reconocen por su id
(`<doc>#<cláusula>::f<n>`), no por el primer `]`, porque un pie puede llevar corchetes.

## 1 · Qué hace el brief

- **OMML → LaTeX** (`corpus/omml.py`): `m:f`, `sSub`, `sSup`, `sSubSup`, `rad`, `nary`, `d`, `func`, `acc`,
  `bar`, `m`, `eqArr`, `limLow`/`limUpp`, `r`/`t`; desconocido ⇒ texto de sus `m:t` y `omml_partial`
  (3 en todo el corpus). Línea `$…$`, párrafo `$$…$$`. 13 tests.
- **Figuras** (`corpus/figures.py`): imágenes y vistas previas OLE se registran en
  `ParsedDocument.figures` (último campo del JSON) y dejan en el texto `[Figure: <pie> (<id>)]` /
  `[Figure (<id>)]` / `[Equation (image): <id>]`. El pie es el párrafo de estilo de pie más cercano a ±2,
  dentro de la misma sección, y **nunca un pie que empiece por «Table»** (el estilo `Caption` de Word sirve
  para ambos; es un añadido mío, lo declaro). Fichero por figura bajo `<out>/figures/<doc>/`,
  `figures.json` por pasada. EMF/WMF a PNG con LibreOffice **por lotes de 40** (con un solo proceso para
  toda la lista, 1.079 conversiones fallaban por tiempo en E-HB-32-23A y E-HB-20-07A).
- **Bibliografías:** secciones tituladas «Bibliography» (con o sin número o `Annex X (informative)`), con
  sus subsecciones, fuera del texto citable con motivo `bibliography`; sus tablas, descartadas por lo
  mismo.
- **Decisiones mías, no del brief (para que el chat las vea):** (1) en una celda de tabla aplanada se
  leen ecuaciones y figuras, pero **el enrutado de la tabla se sigue decidiendo con el texto de antes**
  (así una celda que solo tenía una ecuación no cambia el destino de la tabla); (2) los **títulos**
  (cláusulas, DRD, título y subtítulo del documento) se leen sin ecuaciones ni marcadores, porque un
  marcador en un título corrompía el nombre de la cláusula (lo vi en E-HB-60-10A y Q-ST-70-05C); los
  objetos que hay en un título quedan `dropped` con motivo `in_title`; (3) los objetos dentro de texto
  tachado o movido (`w:del`, `w:moveFrom`) quedan `dropped` con motivo `tracked_deletion`.

## 2 · Declaración previa (antes de medir `s18f`)

Barrido de los 171 DOCX de `parse_ready/`: **tres** documentos tienen una sección «Bibliography»
(estilo `Annex1`): **Q-HB-80-02 Part 1A, Q-ST-70-54C y U-ST-20C**. Solo en ellos puede quitarse texto
(`s18f_bibliography_declared.json`). Los demás cambios de chunks solo pueden ser añadir ecuaciones y
marcadores o reajustes de troceo.

## 3 · Objetos: antes y después

Ecuaciones, OLE e imágenes de los 171 documentos (`object_coverage`, `s18e` → `s18f`):

| Tipo | `s18e` | `s18f` kept | `s18f` dropped (motivo) |
|---|---|---|---|
| OMML en línea | 972 dropped | **965** (3 `omml_partial`) | 7 (`in_table_mark` 4, `in_table_discard` 3) |
| OMML de párrafo | 495 dropped | **492** | 3 (`in_table_discard`) |
| OLE | 2.575 dropped | **2.378** | 5 `in_title`, 1 `no_preview`, 1 `navigation_index`, 122 `tracked_deletion`, 61 `in_table_discard`, 7 `in_table_mark` |
| Imágenes | 2.827 dropped | **2.423** | 171 `no_containing_section` (portada y front-matter), 161 `tracked_deletion`, 10 `in_text_box`, 54 `in_table_discard`, 8 `in_table_mark` |

`unclassified` = 0 para los tres tipos. Los motivos `in_table_*` llevan el nombre del mecanismo de la tabla
(no hay un único «in_discarded_table» como en el brief): son los que ya tenía `object_coverage`.
Ficheros de figura: **4.973 ficheros, 264,0 MB, 0 conversiones fallidas** (origen: 2.165 WMF y 1.299 EMF convertidos a PNG, 1.025 PNG, 484 JPEG/TIFF/GIF;
guardados: 4.489 PNG, 484 otros).
Chunks con LaTeX: 378; con marcador de figura o ecuación: 2.401.

## 4 · Guardas

| Guarda | Resultado |
|---|---|
| **G0** contrato intacto | `corpus/manifest.yaml` (sha idéntico), `data/processed/` (hashes de ficheros idénticos) y la huella `ab3fce8b5cb1a0d4` sin tocar. **`data/raw/`: 202 ficheros, ninguno modificado desde el 29-nov (mtime).** El hash combinado `56ff8ec276255598` **no he podido recalcularlo**: no sé con qué algoritmo se obtuvo en el brief 4 (probé seis variantes, ninguna da ese valor) y no quedó guardado. La comprobación es por mtime y porque esta pasada solo escribe bajo `s18f/`. **Cumplida (parcial en el hash)** |
| **G1** solo añade | Comparación a nivel parseado (secciones, requisitos y tablas de `processed/` de `s18e` y `s18f`, sin ecuaciones ni marcadores, por palabras): **idénticos en 161 de 171 documentos; en 10 hay diferencia solo en tablas** — 3 son las bibliografías declaradas (3 tablas descartadas) y 7 son tablas donde una celda con solo ecuación tenía su etiqueta omitida y ahora la lleva (`Etiqueta: $…$`), lo que añade la palabra de la etiqueta; en todas el texto de antes es subsecuencia del de ahora. Ninguna sección ni requisito cambia. **Cumplida.** Troceo: 55.774 → **55.956** chunks (+182), tokens 7.524.884 → **7.649.107** (+1,65 %), chunks de más de 512 tokens 2.414 → **2.530** (+116); mayores subidas E-ST-70-32C +33, E-HB-20-07A +20, E-HB-20-05A +12, Q-ST-70-54C +10 |
| **G2** contabilidad cerrada | **Cumplida:** `unclassified` = 0; todo lo que no es `kept` lleva motivo (§3) |
| **G3** transcripción | 12 ecuaciones: **11 equivalentes, 1 no verificable** (§5). No se supera el umbral «más de una no equivalente». **Cumplida** |
| **G4** oráculo | **FALLA. Se para y no se itera.** `pdf_in_chunks_distinct` baja en documentos que no son bibliografía: **E-ST-50-14C −0,09 puntos, E-ST-32-03C −0,05, E-ST-32-11C −0,03.** Bajan, como se esperaba, las tres bibliografías: U-ST-20C −3,26, Q-ST-70-54C −0,75, Q-HB-80-02 Part 1A −0,74. Suben 9 documentos con OMML (E-HB-32-23A +0,23, Q-ST-70-05C +0,14, Q-ST-70-01C +0,10, E-ST-70-41C +0,04, E-ST-10-04C +0,03, Q-ST-70-60C +0,03, y tres más con +0,02) |

### Por qué falla G4 (por documento)

El cuerpo del LaTeX contiene palabras (`frac`, `alpha`, `times`, `sqrt`…) que no están en el PDF e
interrumpen los shingles que cruzan la ecuación: es el mismo mecanismo que el de la marca `[deleted:`.
Como evidencia, no como resultado de la guarda, recalculé quitando también el cuerpo de las ecuaciones
`$…$`/`$$…$$` en los tres documentos: **vuelven exactamente al valor de `s18e`** (E-ST-32-03C 0,803 → 0,8025
con LaTeX → 0,803 sin él; E-ST-32-11C 0,7567 → 0,7564 → 0,7567; E-ST-50-14C 0,7809 → 0,7800 → 0,7809). El
texto de la ecuación está, y no se esperaba que coincidiera con el PDF; la guarda lo trata como pérdida.

## 5 · G3: la muestra (capturas en `data/diagnostics/s18f/g3/`, índice en `g3.json`)

Captura de la página del PDF renderizada con LibreOffice (no hay otro renderizador en el entorno; no
añadí dependencia). El PDF se renderiza con tipografía degradada en las ecuaciones, pero el contenido se lee.

| # | Documento y cláusula | LaTeX emitido | En el PDF | Veredicto |
|---|---|---|---|---|
| 1 | E-ST-70-41C A.1.1 (p. 610) | `${∙b}_{1}{b}_{2}...{b}_{p-1}$` | «·b₀ b₁ b₂ … b_{p−1}» (render ilegible en el primer subíndice) | **no verificable** (el subíndice del primer término no se distingue en la captura) |
| 2 | E-ST-70-41C A.1.3 (p. 611) | `$Exponent = 0$` | «Exponent = 0» | equivalente |
| 3 | E-ST-70-41C A.2.1 (p. 613) | `${0000 0000 0000}_{16}$` | «0000 0000 0000₁₆» | equivalente |
| 4 | E-ST-70-41C B.2.1 (p. 615) | `$1,54 \times {10}^{-5}$` | «1,53 × 10-5» | equivalente **al DOCX**: la fuente Word dice 1,54 y el PDF publicado 1,53 (discrepancia entre las dos fuentes, no del conversor) |
| 5 | E-ST-70-41C 9.3.1 (p. 609) | `$1 \leq  N \leq CPDU maximum number of instructions$` | «with 1 ≤ N ≤ C… (CPDU maximum number of instructions)» | equivalente |
| 6 | E-ST-70-41C A.1.2 (p. 611) | `$${\left( -1 \right)}^{sign}\times {2}^{exponent-127}\times (1,fraction)$$` | (−1)^sign × 2^(exponent−127) × (1, fraction) | equivalente |
| 7 | E-ST-10-03C Rev.1 6.2 (p. 92) | `${T}_{max}^{A}$` | T_max^A | equivalente |
| 8 | E-ST-10-03C Rev.1 6.2 (p. 92) | `${T}_{max}^{Q}$` | T_max^Q | equivalente |
| 9 | E-ST-10-03C Rev.1 6.3 (p. 92) | `${T}_{min}^{A}$` | T_min^A | equivalente |
| 10 | E-ST-10-03C Rev.1 6.4 (p. 92) | `${T}_{max}^{Q}$` | T_max^Q | equivalente |
| 11 | E-HB-32-23A Rev.1 6.2 (p. 46) | `${\sigma }_{y}$` | σ_y | equivalente |
| 12 | E-HB-60-10A 5.5.4 (p. 53) | `${e}_{Total}={c}_{1}{\varepsilon }_{1}+{c}_{2}{\varepsilon }_{2}+\ldots +{c}_{N}{\varepsilon }_{N}$` | e_Total = c₁ε₁ + c₂ε₂ + … + c_Nε_N | equivalente |

Las ecuaciones se eligen espaciadas entre las que tienen texto de contexto que localiza la página
(6 de E-ST-70-41C, 4 de E-ST-10-03C Rev.1, 2 de handbooks: E-HB-32-23A y E-HB-60-10A; E-HB-20-07A no
dio candidatas localizables). Los cuatro de E-ST-10-03C salen de la misma tabla (6.2 a 6.4) porque el
documento tiene pocas ecuaciones en prosa.

## 6 · Qué necesito del chat

1. **G4 falla por el LaTeX** (3 documentos, ≤ 0,09 puntos). Elegir una: (a) el oráculo, ya
   normalizando los `$`/`$$`, **ignora también el cuerpo de las ecuaciones** (es lo que el brief dijo en el
   caso de la marca de tachado: es una regla de normalización, no toca la §0 de decisions-4; con ella los
   tres documentos vuelven a su valor de `s18e`, medido arriba); (b) aceptar la bajada porque la ecuación
   está en el chunk y el LaTeX «no se espera que coincida con el PDF», como dice el brief; (c) otra guarda.
   Recomiendo (a).
2. **El hash combinado de `data/raw/`** (`56ff8ec276255598`): decir con qué algoritmo se calculó o
   registrar uno nuevo desde ahora (propongo SHA-256 de las líneas `sha256 *nombre` ordenadas, que
   da `109c7553295b5fa2` el 2-dic).
3. Mis tres añadidos de §1 (pie que no empiece por «Table», enrutado de tablas con el texto anterior,
   títulos sin marcadores). Si alguno no se quiere, se quita.
4. **Impacto en lo servido** (sin UAT: el producto no cambia): de los 26 documentos vivos, **22 cambian
   de chunks** al re-embeber (143 chunks de E-ST-70-31C, 22 de E-ST-70-41C…), casi todo marcadores de
   figura. Es la entrada de S19.
5. Nada commiteado. Con la decisión de (1) y el commit: `feat: ecuaciones OMML a LaTeX, figuras con
   marcador y fichero, y bibliografías fuera del texto citable`, `closes #78`, `refs #14`. `CHANGELOG.md`,
   `ARCHITECTURE.md` §5 y `corpus/RUNBOOK.md` ya están escritos en el árbol de trabajo.

## Remate 6b

**Ecuación 1 de G3 (E-ST-70-41C A.1.1): es del fuente.** El párrafo del DOCX contiene un único `oMath`
cuyo texto es `∙b₁b₂…b_{p-1}`: la base del primer subíndice es `∙b`, y no hay `b₀` ni en ese `oMath` ni en
el resto del párrafo. El conversor emite lo que dice el OMML (`${∙b}_{1}{b}_{2}...{b}_{p-1}$`). Otro
`oMath` del mismo anexo sí escribe `b₀∙b₁b₂…`; el de A.1.1 no. Veredicto: **equivalente al DOCX**; la
captura del PDF muestra `b₀`. Misma nota que la ecuación 4 (#80). No hay defecto del conversor y no se
rehizo `s18f` por esto.

**G4 normalizada** (el oráculo ignora el cuerpo de `$…$`/`$$…$$`; la ecuación no cruza línea, para que un
`$` suelto en prosa no se coma el texto de después: E-ST-70-31C y E-ST-70-32C tienen dos). Línea base:
los chunks de `s18e` medidos con la **misma** regla, no `s18e/oracle.csv`.

| Documento | `s18e` | `s18f` | Δ | Causa |
|---|---|---|---|---|
| ECSS-U-ST-20C | 0,8111 | 0,7785 | −0,0326 | bibliografía (declarada) |
| ECSS-Q-ST-70-54C | 0,8850 | 0,8775 | −0,0075 | bibliografía (declarada) |
| ECSS-Q-HB-80-02 Part 1A | 0,8555 | 0,8481 | −0,0074 | bibliografía (declarada) |
| **ECSS-Q-ST-70-16C** | 0,6843 | 0,6842 | **−0,0001** | **no es bibliografía** |

Sube en documentos con OMML (máximo +0,0003 con esta regla). Los tres documentos de la medición
anterior (E-ST-50-14C, E-ST-32-03C, E-ST-32-11C) quedan en 0,0000.

**G4 falla por un caso:** Q-ST-70-16C pierde 3 shingles de 16.323 (`ariane group example of`,
`courtesy ariane group example`, `group example of determination`). El pie de una figura dice
«(courtesy ArianeGroup)» y ahora vive dentro de `[Figure: <pie> (<id>)]`; el oráculo quita el marcador
entero, pie incluido, y las palabras del pie, que sí están en el PDF, dejan de contar. Es una
limitación de la regla (el marcador arrastra el pie), no pérdida de texto del parser: el pie sigue en el
chunk. **Se para.** Medí, y descarté sin adoptarlo, conservar el pie en la normalización: baja 6
documentos no bibliográficos más (hasta −0,0017), porque las palabras del pie rompen shingles contra el
texto vecino del PDF. No se iteró más.

Preguntas para el chat: (a) aceptar −0,0001 de 70-16C como redondeo de normalización (3 shingles) y
cerrar con la regla actual; (b) normalizar el pie de otra forma (p. ej. excluir pie y vecinos en ambos
lados); (c) otra guarda.

**Cierre (decisión del chat, 4-dic).** Opción (a): se acepta −0,0001 de Q-ST-70-16C (3 shingles de
16.323). Es una limitación conocida de la regla de normalización —el marcador de figura arrastra el
pie, que sí está en el chunk—, no pérdida de texto del parser. La regla no cambia. Ecuación 1: equivalente
al DOCX, misma nota que #80. Hash de `data/raw/` documentado en `corpus/RUNBOOK.md`.
