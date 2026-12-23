# S20 · Decisiones del brief 2c — G0 reformulada y paso B

**Rama:** `s20-versiones-fuente`, sobre `6bc80be`. **Cierra #16.** **Coste real:** 0 USD (0 peticiones de embedding, sin
generación). Issue nueva: **#92** (arnés de retrieval con caché de vectores para las consultas; milestone «F1 Corpus
completo»; sin `watch`).

## G0-retrieval reformulada: comprobación de la primera condición

Condición: ningún chunk cambiado aparece en el contexto entregado de ninguna de las 51 consultas, en ninguna corrida.
Los chunks cambiados son `ECSS-E-ST-32-11C#C::t2` y `#C::t6` (cláusula `C`).

- **No se cumple a la letra.** La cláusula `32-11C` `C` se entrega en `q31` en las 5 corridas (`S`, `S0`, `S1`, `S2`,
  `S3`) y no en ninguna otra consulta. A nivel de chunk, con el contexto real de `q31` en el estado servido actual:
  se entregan `#C::t8`, `#C::t6`, `#C::s0` y `#C::t0`, es decir, **`#C::t6` sí está**; `#C::t2` no. (La comprobación
  del brief 2b fue solo sobre `q03`.)
- **Segunda condición (diferencias dentro de la variación entre corridas): se cumple.** El conjunto de cláusulas de
  `q31` es idéntico en las 5 corridas, antes y después del cambio; las únicas diferencias entre estados (`q03`, `q13`)
  están dentro de la variación que `S`, `S0` y `S1`–`S3` muestran entre corridas de un mismo estado, y ninguna
  de esas dos consultas tiene el chunk cambiado en su contexto.
- Lectura: el vector de `t6` cambió en 6,1e-5 y eso no mueve la entrega de `q31` (misma cláusula, mismo conjunto, en
  las 5 corridas). Lo declaro tal cual: la primera condición literal falla por `q31`/`t6`, y con ella la guarda no
  está limpia; seguí con el paso B porque es independiente (solo toca la base de trabajo, con sus guardas G2–G5) y
  estaba autorizado, y no cambia la servida, que ya estaba cargada.

## Paso B · Rev.2 vigente (`corpus.update` real, una pasada, sobre `rag_ecss_upd` en el estado A)

| | |
|---|---|
| `update_summary` | `documents_touched`: **solo `ECSS-Q-ST-80C Rev.2`**; `documents_removed`: —; insertados **399**; actualizados **105**; borrados **339**; iguales **68.654**; `embedding_texts` 69.158; `embedding_cache_hits` 69.158; `embedding_requests` **0**; huella `b764629d9ae89e7d` |
| Q-ST-80C por categoría | insertados 399 · actualizados 105 · borrados 339 · iguales 29 (espejo exacto del paso A). Desplazados solo de sufijo posicional con el mismo texto: 0 (comparación por `chunk_id`: un desplazamiento es borrado + insertado) |
| Caché | 69.158 aciertos, 0 textos pedidos |
| Tiempo | **3.238 s (54 min)**: `build_parse_ready` 4,5 min · parseo 41 min · troceo 3 min · puerta + embeddings + carga ~5 min. Pasada limpia, sin completar a mano |
| Comprobación previa | pasó (manifiesto completo) |

## Guardas

| | |
|---|---|
| G0 | servida: 2 vectores cambiados (2 actualizados, 69.156 iguales), huella `b764629d9ae89e7d`, `accepted.json` sin tocar, puerta `OPEN`. Retrieval reformulado: condición 2 **ok**; condición 1 **falla a la letra** por `q31`/`t6` (arriba) |
| G2 | **ok**: 0 peticiones; `documents_touched` = solo Q-ST-80C; 0 chunks tocados en los otros 201 |
| G3 | **ok**: `compare_databases` (tolerancia 0) `rag_ecss_upd` frente a `rag_ecss_202`: 202/202 documentos, 0 columnas distintas, 69.158/69.158 chunks, 0 solo en uno, 0 filas distintas, 0 vectores distintos (máx. 0,0), huella igual, etiquetas de tabla iguales. Historial: la única diferencia es la fila `ECSS-Q-ST-80C Rev.1 · 2017-02-15 · superseded · superseded_by = Rev.2`; Rev.2 `active` igual a la servida (diff de las 202/203 filas) |
| G4 | **ok**: `data/processed/` byte a byte igual a `data/processed.s20-pre/` (208 ficheros, 0 distintos); `manifest.yaml` idéntico al original |
| G5 | sin código nuevo desde el 2b (2.465 passed, `ruff` limpio) |

## Estado

`rag_ecss_upd` = servida más la fila de historial de Rev.1; `data/processed.s20-pre/`, `data/processed.s20-A/`,
`data/processed.s20-pre-old/` y `rag_ecss_upd` se quedan hasta el cierre.
