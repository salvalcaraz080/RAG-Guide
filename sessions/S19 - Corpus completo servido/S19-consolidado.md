# S19 — Consolidado: corpus completo servido (F1, segunda parte)

**Rama:** `s19-corpus-servido`, de `43ef5af` a `00796f9`, con 6 commits. **Coste real:** unos
**1,8 USD**:
- embeddings: 0,42 USD del brief 2, hasta 0,2 de una pasada cortada y 0,21 del brief 5;
- generación: 0,58 USD del brief 4 y 0,59 del brief 5;
- UAT: unos 0,01 USD.

**Estado final demostrable:** la pila sirve los **202 documentos** (`rag_ecss_202`). La evaluación sobre
el corpus completo está **aceptada por Salva** (`9448c8a6b0a3a863`) y la puerta está `OPEN`. Una pregunta
de un dominio nuevo (márgenes de seguridad en uniones atornilladas) se responde con citas verificadas.

## Objetivo y si se cumplió

| Medida del plan | Resultado |
|---|---|
| 202 documentos en la base, 0 fugas | **Cumplido.** 202 documentos y 69.158 chunks, todos con vector; 0 fugas y 0 marcadores |
| Golden set ampliado, retrieval `VALID` | **Cumplido.** v4: 51 consultas (+22 de dominios nuevos), protocolo 1.3, `VALID` |
| Evaluación aceptada sin regresión en el CORE | **Cumplido.** En las 29 de v3, recall 0,87 → 0,87 y precisión 0,85 → 0,81, con 0,05 de margen. En las 51: recall 0,84, precisión 0,79 y `verified` 1,00 |
| Latencia de la búsqueda exacta | **Cumplido.** p95 de la etapa `db`: 252 ms con 69.000 vectores (frente a 122 ms con 26 documentos). No hace falta índice |

## Briefs

| Brief | Commit | Veredicto | Qué dejó |
|---|---|---|---|
| 1 · Troceo e higiene | `60ca68a` | ok | Tokenizador real; tablas cortadas entre filas; marcadores fuera de `chunk_all`; títulos heredados (Q-ST-80C 0,42 → 1,00). De 3.655 chunks de más de 512 tokens a 14. G5 se aceptó medida por cláusula |
| 2 · Promoción | `cff9911` | ok | Puerta de cobertura en el pipeline; base `rag_ecss_202` en paralelo; parada por el NUL del adaptador PDF. Coste por encima de lo declarado (pasada cortada) |
| 3 · Conjuntos | `f2ef6ac` | ok | Golden set v4 y abstención v3 (23 casos), re-juicio ciego de q12/q14 y medición `VALID` |
| 4 · Evaluación | `97d81e9` | ok como medición, **no aceptada** | Encontró #85: el parser perdía `w:noBreakHyphen` (signos menos). La abstención G3 quedó en 0,87 (#86) |
| 5 · #85 y aceptación | `8529b80` | **ok, aceptada** | Guiones recuperados (10.970); 26 citas remapeadas sin cambiar ningún juicio; re-embebido; pasada y UAT |
| 6 · Cierre | `00796f9` | ok | Veredictos transcritos, la pila sirve 202, documentación al día |

## Decisiones que cambiaron el plan

- **Sin remapeo de juicios ni `chunk_id` estructural.** Los juicios van por cláusula. Un re-troceo
  completo conservó las 1.203 claves y las 683 citas.
- **Tablas por filas, sin repetir la cabecera.** Cada fila ya lleva sus etiquetas.
- **Base nueva al lado de la servida**, en vez de `TRUNCATE`: así hubo vuelta atrás y comparación
  directa.
- **No se acepta una evaluación hecha sobre texto que pierde signos.** Se repitió la pasada tras
  arreglar #85.
- **a24 (3/3 → 2/3) se aceptó como variación del modelo.** Exigir «3 de 3 sin excepción» a un modelo
  no determinista con tres ejecuciones era una guarda mal planteada. Queda escrito como excepción, no
  como regla.

## UAT (`S19-uat-2.md`, `S19-uat-5.md`)

| Veredicto | Casos |
|---|---|
| `ok` | 6: unión atornillada, revisiones de E-ST-40C, FMECA t1 y t2, derating (retrieval, brief 2), MOS (retrieval) |
| `partial` | 3: recubrimientos de radiadores (dos veces) y derating de cerámicos |
| `ko` | 1: FMECA t3, cambio de tema (#84) |

0 registros `pending`.

## Issues

- **Se cierran con el merge:** #14, #15, #18–#25 y #85.
- **Abiertas en S19:**
  - #83: tablas que son imagen en el Word;
  - #84: cambio de tema en multiturno;
  - #86: premisas falsas no detectadas;
  - #87: el título de la cláusula no llega al modelo («ceramic»);
  - #88: catálogo vacío con la clave nueva.
- **Siguen para S20:** #16 (versiones) y #17 (enlace a la fuente y figuras).

## Debilidades conocidas (lo que un ingeniero notaría hoy)

1. **Valores en imágenes (#83).** Derating de EEE, ecuaciones del handbook de uniones atornilladas y
   figuras: el sistema localiza la cláusula, pero no puede dar el número. No lo inventa (G6).
2. **Alcance en el título (#87).** El sistema no sabe que la familia 01-01 son condensadores cerámicos.
3. **Cambio de tema (#84).** Da un rechazo falso cuando el usuario cambia de tema en la misma sesión.
4. **Premisas falsas nuevas (#86).** 3 de 11 no se detectan.
5. **Sin ejemplos en la portada (#88)** hasta regenerar y revisar el catálogo.

## Estado del roadmap

**F1, puntos 1, 2, 3 y 6 cumplidos.** Falta el **4 (versiones, #16)** y el **5 (enlace a la fuente, #17)**.
El criterio de salida de F1 no se cumple todavía: falta la actualización incremental probada con una
revisión real.

## S20 — punto de entrada

1. **#16, versiones** con caché de vectores por hash del `embed_text`. La prueba incremental usa una
   revisión histórica: se indexa la anterior de un documento vivo como vigente y se publica la
   siguiente.
2. **#17, enlace a la fuente** y figuras servidas bajo la cita. El adaptador PDF ya guarda las páginas.
3. **#88, catálogo:** regenerar y revisar después de cualquier cambio de prompt, porque la revisión es
   a la vez medición y reposición.
4. **Candidatas con medición propia**, cada una en su brief: #87 (título como atributo del `<source>`,
   mueve el prompt), #84 (condensación de la query) y #83 (texto de las regiones-imagen desde la capa
   del PDF).

## Guide

Entradas graduadas, todas ejercitadas con números de S19 y fundidas en las que ya existían:

- **Fase 2.7, tokenizador real.** Ejercitado: de 3.655 a 14 chunks sobre la ventana, con tablas cortadas
  por filas.
- **Golden set, unidad de relevancia por cláusula.** Ejercitado: 1.203/1.203 claves tras el re-troceo.
  Las citas se remapean, no se re-juzgan.
- **Medir retrieval, entrada nueva:** al crecer el corpus, volver a medir las consultas viejas y ampliar
  el set antes de pagar generación. CORE 0,348 → 0,346 con `top_k` fijo.
- **Abstención:** los casos caducan al crecer el corpus (3 de 4 «fuera del corpus» pasaron a tener
  respuesta).
- **Fase 2.5, nodo raíz:** una puerta de cobertura agregada no ve una pérdida concentrada, y una cita
  `verified` hereda las pérdidas del parser (`noBreakHyphen`).
- **Retrieval conversacional:** el disparador de la condensación se cumple (R@k 0,11 frente a 0,18;
  rechazo falso).

No se gradúa la puerta de cobertura como técnica propia, porque ya estaba en el nodo raíz.

## Cierre

PR a `main` abierta por el chat. Salva la mergea con «Create a merge commit». Los cambios de
`RAG-Guide` (sesión S19, Guide, roadmap) quedan sin commitear en el repo de la Guide.
