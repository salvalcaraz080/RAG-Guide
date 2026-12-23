# S20 · Decisiones del brief 2b — Un texto, un vector; comprobación previa y paso B

**Rama:** `s20-versiones-fuente`, sobre `71d80bd`. **Estado: PARADO antes del paso B por la guarda G0
(retrieval, 1 de 51).** No cierra #16. **Coste real:** 0 USD (0 peticiones de embedding; 5 pasadas de 51 consultas
de embeddings de consulta, < 0,001 USD). 0 generación.

## Hecho

| Pieza | Resultado |
|---|---|
| Decisión 1 · un texto, un vector | `embed_all` con la caché y clave inválida: 69.158 aciertos, 0 peticiones. `embeddings.npy`: cambian exactamente 2 filas, `ECSS-E-ST-32-11C#C::t2` y `#C::t6`; `embeddings.json` idéntico. Carga por presencia contra `rag_ecss_202` (≈ 7 min): **2 actualizados, 0 insertados, 0 borrados, 69.156 iguales**, `documents_touched` 1, 0 retirados. Huella `b764629d9ae89e7d` (1 sola en los 69.158 chunks), puerta `OPEN` (`output_key 9448c8a6b0a3a863`), `accepted.json` sin tocar. La carga y `compare_databases` siguen sin tolerancia |
| `data/processed.s20-pre/` | Rehecha desde los artefactos nuevos (+ `manifest.yaml.orig`); la anterior en `data/processed.s20-pre-old/` (no se borra). `data/processed/` coincide con la nueva |
| Decisión 2 · comprobación previa | `update.missing_sources` y `SourcesMissing`, antes de cualquier etapa (también en `--dry-run`). Sin fuente en `data/raw/`, o sin `data/pdf_text/<stem>.json` si la fuente es Word (un PDF-fuente no lo necesita). El punto de entrada la trata como rechazo (salida 1). Sin `--resume` |
| G1 | **ok.** Manifiesto real: sin problemas, 0,53 s. Cache de texto de PDF a la que le falta Rev.2 de Q-ST-80C: nombra `ECSS-Q-ST-80C Rev.2: no PDF text in …` en 0,26 s. 7 tests de contrato nuevos (`TestMissingSources`, `TestUpdateRefusesBeforeParsing`) |
| G5 | **ok.** 2.465 passed, 8 deselected; `ruff` limpio |

## G0 · retrieval: falla en 1 de 51

Retrieval con `defaults`, orden de entrega conservado, antes (`S0`) y después (`S1`) de la carga:
**50 de 51 consultas idénticas en cláusulas y orden.** `q03` («How is the criticality category of a software item
determined?»): antes 19 cláusulas, después 20; la añadida es `ECSS-E-ST-40C` `R.1`, en la última posición. Las
primeras 19, idénticas y en el mismo orden.

**Por qué no es efecto del cambio (y por qué paro igualmente).** Repetí la medida del mismo estado servido para ver
la variación entre corridas, sin tocar nada más:

| Corrida | Cuándo | `q03` | `q13` |
|---|---|---|---|
| `S` | 20-dic, antes del cambio, orden no guardado | 20 (con `R.1`) | 14 |
| `S0` | 22-dic, **antes** del cambio | **19** | 13 |
| `S1` | tras la carga | 20 | 13 |
| `S2` | tras la carga | 20 | 13 |
| `S3` | tras la carga | 20 | 13 |

`S0` es la atípica: cuatro corridas entregan 20 para `q03`, entre ellas `S`, anterior al cambio. Las dos filas
cambiadas son de `ECSS-E-ST-32-11C`, que no entra en el contexto de `q03`. Lo más probable es variación del
retrieval entre corridas con el corpus fijo (el embedding de la consulta lo hace el proveedor en cada llamada); no
lo he aislado. La guarda, tal como está escrita («mismas cláusulas en las 51»), no puede cumplirse entre dos corridas
cualesquiera si hay esa variación: conviene que el chat la reformule (p. ej. contra la unión de varias corridas, o
solo para las cláusulas de los documentos que cambian). Las 50 restantes sí salieron idénticas en orden en `S0` y
`S1`.

## Guardas

| | |
|---|---|
| G0 | **falla en su letra** (retrieval 50/51, `q03`, causa probable: variación entre corridas); lo servido sí cumple en el resto: 2 vectores cambiados, huella, `accepted.json`, puerta |
| G1 | ok |
| G2, G3, G4 | **no ejecutados** (dependen del paso B) |
| G5 | ok |

## Estado en que queda todo

- `rag_ecss_upd`: estado A (Rev.1 vigente, huella `379b085e650cd8c6`), con los vectores de la caché; sin cambios.
- `corpus/manifest.yaml`: el original (Rev.2). `data/processed/`: igual a `data/processed.s20-pre/`.
  `data/processed.s20-A/` y `data/processed.s20-pre-old/` se conservan.
- Paso B listo para lanzar: `corpus.update` real con `DATABASE_URL` en `rag_ecss_upd`, ~50 min.

## Pendiente para el chat

1. Reformular G0-retrieval (la variación entre corridas lo hace inalcanzable tal cual) y autorizar el paso B.
2. #16 sigue abierta; no hay `closes #16` en el commit.
