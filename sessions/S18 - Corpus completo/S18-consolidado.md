# S18 — Consolidado: corpus completo hasta antes de embeber (F1, primera mitad)

**Rama:** `s18-corpus-completo`, de `ee094e1` a `64ebe73`, con 6 commits. **Coste LLM real: 0 USD** en
toda la sesión. **Sin UAT:** el producto servido no cambió, y `records.jsonl` no tiene registros de
S18.

## Objetivo y si se cumplió

El objetivo era que los documentos activos parsearan y chunkearan sin regresión, antes de embeber.
**Cumplido.**

| Medida del plan | Resultado |
|---|---|
| Activos con `parse_all` y `chunk_all` limpios o con exclusión razonada | **202 de 202 parsean y chunkean.** 171 vienen de Word y 31 de PDF. 0 con fallos duros de verificación (eran 8) y 0 rotos (era 1) |
| `verify_parser` sin fallos nuevos | Hay un fallo duro nuevo, **INV7**: un documento sin chunks citables no pasa. 0 fallos duros en los 202 |
| Los 26 vivos re-parsean idénticos, salvo cambios declarados | **No idénticos, por diseño:** 22 de 26 cambian por reparaciones declaradas (figuras, ecuaciones, tablas, `moveFrom`, tachado). Ningún cambio fuera de lo declarado. Entran en S19 con el re-embebido completo |
| Coste LLM | 0 USD |

## Briefs

| Brief | Commit | Veredicto | Qué dejó |
|---|---|---|---|
| 1 · Diagnóstico | `a9f1d2a` | ok | Inventario renovado (0 cambios desde agosto) y dos fallos del scraper corregidos (multiparte y URL relativa). 176 ficheros descargados. Pasada `full_pass` sin embeber |
| 2 · Requisitos sin estilo | — | **descartado** | La premisa era falsa: leí `requirements_with_id` como el total. La letra de requisito queda en #77 |
| 3 · Verificación y estructura | `105246e` | ok | E-HB-10-12A pasa de 0 a 304 chunks, nace INV7, los sub-ítems huérfanos van al cuerpo y REC2/REC3/INV3 se tratan como del fuente |
| 4 · Contabilidad y oráculo | `5db1cf9` | ok | `object_coverage` y oráculo de cobertura contra el PDF |
| 5 + 5b · Alarma inversa | `e5adfe3` | ok | La cabecera combinada deja de repetirse, `moveFrom` sale y el tachado se marca `[deleted: …]` |
| 6 + 6b · Ecuaciones y figuras | `81f8b92` | ok | OMML → LaTeX, 4.973 figuras con marcador y fichero, bibliografías excluidas |
| 7 + 7b · Ruta PDF | `64ebe73` | ok | Adaptador PDF para los 31 sin OCR (cobertura 96–100 %) y una sola regla de bibliografía |

Seis briefs pararon en una guarda y se resolvieron con un remate del chat (5b, 6b, 7b y las dos
paradas del 6b y del 7b). En cuatro casos la causa era la propia guarda, no una pérdida (ver Guide).

## Estado del corpus completo, sin promover (`data/diagnostics/s18j`)

| Cifra | Valor |
|---|---|
| Documentos | 202 (171 Word, 31 PDF) |
| Chunks | 67.195 (11.305 de PDF) |
| Tokens a embeber | 10.997.753; ~0,22 USD con `text-embedding-3-small` |
| Chunks de más de 512 tokens | 2.396 (1.232 de PDF); 24 sobredimensionados |
| Requisitos | 31.341 (13.544 con UID de DOORS) |
| Figuras | 4.973 ficheros de la ruta Word (~266 MB); las de PDF van registradas sin fichero |
| Cobertura contra el PDF (Word) | mediana 93,2 % del PDF en los chunks |

`data/processed/`, el manifiesto, la base y la huella `ab3fce8b5cb1a0d4` **siguen siendo los del corpus
de 26**. La promoción va en S19.

## Fugas conocidas en producción (sin hotfix)

- Q-ST-80C Rev.2: el «Expected output» sale duplicado en 21 requisitos (`moveFrom`).
- M-ST-40C Rev.1 L.6: definiciones tachadas que se sirven como vigentes.
- E-ST-70-41C y E-ST-70-31C: ecuaciones y figuras ausentes del texto citable.

**Sin hotfix:** no hay URL pública y S19 re-embebe todo. La evaluación aceptada no las detectó, porque
ninguna consulta del golden set depende de una fórmula.

## Issues

- **Cerradas:** #12 (diagnóstico), #13 (ruta PDF), #78 (ecuaciones y figuras).
- **Avanza, sigue abierta:** #14 (generalización del parser; queda E1-07, los títulos de Q-ST-80C).
- **Abiertas en S18:**
  - #77 `watch`: letra de requisito en la cita;
  - #79 `watch`: cuadros de texto y texto de diagramas;
  - #80 `watch`: discrepancias numéricas entre DOCX y PDF;
  - #81 `watch`: falso positivo de la regla de bibliografía en E-HB-20-05A.

## Límites conocidos (en `ARCHITECTURE.md` §5)

- **Ruta PDF:** tablas como texto corrido, ecuaciones como las da la capa de texto y figuras sin
  fichero.
- **E-HB-32-22A:** 33 cláusulas fundidas con la anterior (capa de texto desordenada).
- **E-ST-60-10C 4.2.4.2.1:** un requisito queda como prosa.
- **Bibliografía:** 4 chunks residuales mal atribuidos (Q-HB-30-03A y E-HB-32-22A F).
- **Oráculo:** «explicado» significa que había un objeto en la cláusula, no que sea la causa exacta.

## Estado del roadmap

**F1 en curso.** De los 6 puntos de F1:
- **Completos:** 1 (diagnóstico), 2 (PDF) y 3 (generalización del parser), salvo E1-07.
- **Pendientes para S19:** 4 (versiones), 5 (enlace a la fuente y figuras) y 6 (golden set y
  re-aceptación).

**El criterio de salida de F1 no se cumple aún:** falta que los 202 estén en la base y que la
evaluación esté aceptada.

## S19 — punto de entrada

Todo lo que mueve la identidad va junto y una sola vez:

1. **Troceo:**
   - tokenizador real en lugar de caracteres / 4;
   - tablas por grupos de filas con la cabecera repetida, incluida la etiqueta por celda;
   - `chunk_id` derivado de la estructura;
   - #15, que cubre higiene y E1-07.
2. **Oráculo como puerta del pipeline**, con suelos absolutos.
3. **Golden set:**
   - remapear los 1.203 juicios a los ids nuevos;
   - ampliarlo a los dominios nuevos **con consultas que dependan de fórmulas, figuras y tablas**;
   - ampliar abstención y multiturno (#18 a #25). La anotación la hace un subagente nuevo.
4. **Re-embebido de los 202 e ingesta** (~0,22 USD), **pasada de evaluación real y aceptación de
   Salva**.
5. **Versiones con caché por hash** (#16). La prueba incremental usa una revisión histórica real: se
   indexa la anterior de un documento vivo como vigente y se publica la siguiente.
6. **Enlace a la fuente oficial y figuras servidas bajo la cita** (#17).

Probablemente S19 se parte en dos sesiones: primero troceo, golden set y re-embebido, y después
versiones y fuente.

## Guide

Se gradúan 4 entradas, todas ejercitadas y con números de S18:

- **Ampliación del nodo raíz de la fase 2.5:** «absence inside a document that is present». Abarca la
  contabilidad de objetos, el oráculo de segunda fuente, que una puerta de calidad solo protege lo que
  mide, y censar la población antes de fijar el diseño del parser.
- **Patrón:** las marcas de revisión son contenido (`moveFrom`, tachado editorial y su marcador).
- **Patrón:** con los objetos en línea, transcribir lo estructurado, marcar lo que no lo es y no tirar
  nada en silencio.
- **Punto de decisión:** fuentes solo en PDF, capa de texto u OCR.
- **Método** (dentro de «Diagnose before you repair»): leer la definición de una medida, no el
  nombre de su columna, y declarar las invariancias de una guarda «no empeora» sobre una métrica proxy;
  mejor suelos absolutos.

No se gradúan, por estar sin ejercitar todavía: el `chunk_id` estructural y el troceo de tablas (S19).
