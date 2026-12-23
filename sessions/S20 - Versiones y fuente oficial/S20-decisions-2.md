# S20 · Decisiones del brief 2 — Prueba incremental real: Q-ST-80C Rev.1 → Rev.2

**Rama:** `s20-versiones-fuente`. **Estado: PARADO en el paso A por la guarda G2.** El paso B no se ha ejecutado.
**Coste real:** 160 textos embebidos (2 peticiones, < 0,01 USD) más 102 embeddings de consulta (arnés, 2 pasadas de
51); 0 generación. **No cierra #16.**

## Qué se hizo

| Pieza | Resultado |
|---|---|
| Remate 1 · `revision_of` | Devuelve `Rev.1 Corr.1` / `Rev.2 Corr.1` (2 documentos). `doc_id`, `doc_id_cite`, `chunk_id` y `corpus_version` no cambian (manifiesto regenerado: solo 2 líneas `revision`). Cambia el campo `revision` de 345 chunks de `chunks.json` (cite_ref y metadata), que no se guarda en la tabla `chunks`. Test nuevo `tests/corpus/test_identity_revision.py` |
| Remate 2 · `.gitignore` | `.claude/settings.local.json`, más `data/processed.s20-pre/`, `data/processed.s20-A/` y `data/tmp-s20/` |
| Decisión 2 · metadatos en la servida | Carga por presencia contra `rag_ecss_202`: 0 insertados, 0 actualizados, 0 borrados, 69.158 iguales, 0 documentos tocados (2 min 30 s). `documents`: 201 `pub_date`, 202 `source_url`, 61 `revision` no vacía (59 + 2 Corr); historial 202 activas. Huella `b764629d9ae89e7d`; puerta `OPEN` (`output_key 9448c8a6b0a3a863`); `accepted.json` sin tocar |
| Decisión 3 · copia | `data/processed.s20-pre/` (con `chunks.json` ya con la `revision` de los Corr) y `corpus/manifest.yaml` en `data/processed.s20-pre/manifest.yaml.orig` |
| Decisión 4 · Rev.1 | `.docx` bajado con `download_file` y `check_link_identity` (339.295 bytes, identidad `None` = correcta). Sin tocar el scraper. Issue `watch` **#91** |

## Paso A · Rev.1 vigente (corpus.update real sobre `rag_ecss_upd`)

El manifiesto de A lleva Rev.1 con su `revision`, `pub_date` (2017-02-15) y `source_url`, y `corpus_version`
recalculada como la regenera `corpus.manifest` (`2026-11-29.26dd0af0`; la etiqueta se guarda en el fichero y una
edición a mano no la mueve).

**Incidencia 1 · puerta de cobertura.** `corpus.update` parseó 202/202 y troceó, y la puerta rechazó
(`coverage_gate_unmeasurable`: no había texto del PDF de Rev.1 en `data/pdf_text/`). Costó 46 min. Bajé el PDF con
el mismo downloader (`…Rev.1(15February2017).pdf`, identidad correcta), cacheé su texto y completé a mano lo que
sigue a la puerta con las funciones de `update` (`coverage_gate`, `embed_and_load`, `summarise`): **el paso A no es
una pasada limpia de `corpus.update`**. Queda en el RUNBOOK como requisito.

| | |
|---|---|
| `update_summary` | `documents_touched`: `ECSS-E-ST-32-11C`, `ECSS-Q-ST-80C Rev.1`; `documents_removed`: —; insertados **339**; actualizados **107**; borrados **399**; iguales **68.652**; `embedding_texts` 69.098; `embedding_cache_hits` 68.938; `embedding_requests` **2**; huella `379b085e650cd8c6` |
| Q-ST-80C, por categoría | insertados 339 · actualizados 105 (mismo `chunk_id`, texto distinto) · borrados 399 · iguales 29. Desplazados solo de sufijo posicional con el mismo texto: **0** (la comparación es por `chunk_id`: un desplazamiento aparece como borrado + insertado) |
| Caché | 68.938 aciertos; 160 textos pedidos (los de Rev.1 que Rev.2 no tiene); 2 peticiones |
| Tiempo | build 2.813 s (parseo 42 min, troceo 3 min, puerta hasta el rechazo); puerta + embeddings + carga 264 s |

### G2 falla: se tocó un documento más

Los 107 actualizados son los 105 de Q-ST-80C **más 2 de `ECSS-E-ST-32-11C`** (`#C::t2` y `#C::t6`). Son los dos
textos repetidos que el brief 1 declaró (vectores originales que ya diferían entre sí); la caché guarda un solo
vector por texto, y ese difiere del almacenado en 6,1e-5. La carga compara en float32 exacto, así que los reescribe.
`compare_databases` (A frente a servida) lo confirma: 107 vectores distintos, y esas 2 filas son las únicas fuera de
Q-ST-80C (verificado por SQL: 316/316 chunks, 2 distintos, 6,1e-5).

**Por qué no seguí.** Es la guarda preregistrada G2, y ocurrirá en cualquier carga con la caché: no depende de
Rev.1. Además G3 (vectores con tolerancia 0 frente a la servida) fallaría igual tras el paso B por esas 2 filas.
Es una contradicción entre G2/G3 y la tolerancia de 1e-4 que el brief 1 aceptó, y es decisión del chat cómo
resolverla (comparar con tolerancia en la carga; o poblar la caché con el vector almacenado en lugar del primero;
o aceptar los 2 chunks como excepción declarada).

## Estado en que queda todo

- `rag_ecss_upd`: **estado A** (Rev.1 vigente, huella `379b085e650cd8c6`), 69.098 chunks. Historial: Rev.2
  `superseded` por Rev.1 y Rev.1 `active` (comprobado por SQL).
- `corpus/manifest.yaml` y `data/processed/`: **restaurados** a los de antes de la prueba (`data/processed/` igual a
  `data/processed.s20-pre/`, comprobado fichero a fichero). Los artefactos del estado A están en
  `data/processed.s20-A/`.
- `rag_ecss_202`, `accepted.json` y la puerta: sin cambios respecto a la decisión 2.

## Medida para la decisión abierta (parcial, sin generación)

Sin el paso B, uso la **base servida como sustituto del estado B** (la igualdad final de la prueba la daría por
construcción, salvo las 2 filas de 32-11C). D1 y D2 comparan A con la servida; el contexto es el de `defaults`.
Datos: `data/diagnostics/s20b2/{A,S}.json` y `analysis_A_S.json`. «CORE» = las 29 consultas de v3 (versión ≤ 3 en el
golden set), «resto» = las 22 de v4.

| | A frente a B (servida) |
|---|---|
| **D1** consultas con otro conjunto de cláusulas | **22 de 51** (43 %): 22 de las 29 CORE, 0 de las 22 restantes |
| **D2** pares (documento, cláusula) entregados en un estado y sin juicio | **70** (consulta, par) = 43 pares distintos en 20 consultas; todos entregados en A (en la servida no hay ninguno por construcción) |
| **D3** citas de evidencia sobre Q-ST-80C que no casan literalmente en ningún chunk de Rev.1 | **26 de 173** (todas de juicios `relevant`), en 15 consultas; en Rev.2: 0 de 173 |
| **D4** cláusulas de Q-ST-80C juzgadas que no existen en Rev.1 | **144 de 186** (en Rev.2: 0). Ojo: Rev.1 numera 5.x/6.x distinto, y muchas son numeraciones nuevas de Rev.2 |

No aplico la regla del plan. Para la lectura: el cambio es de CORE casi entero y en un estándar con 399 chunks
borrados y 339 nuevos, un caso extremo; 22/51 queda por encima de 1/3 de la regla.

## Guardas

| | |
|---|---|
| G0 | `rag_ecss_202` cambia solo en `documents` e historial; 69.158 chunks; huella `b764629d9ae89e7d`; `accepted.json` sin tocar; puerta `OPEN` — **ok** |
| G1 | paso A: 2 peticiones, 160 textos, todos de Rev.1 y ausentes de la caché — **ok**; paso B: no ejecutado |
| G2 | **falla**: 2 chunks de E-ST-32-11C actualizados además de Q-ST-80C |
| G3 | no ejecutado (fallaría por las mismas 2 filas) |
| G4 | restauración comprobada, pero tras el paso A y no tras el B; el manifiesto vuelve al original con la `revision` de los 2 Corr |
| G5 | suite verde: 2.459 passed, 8 deselected; `ruff` limpio; test de `revision_of` con los corrigenda |

## Pendiente para el chat

1. Cómo resolver G2/G3 con la tolerancia de 1e-4 (opciones arriba); después, el paso B (~50 min, 0 peticiones
   esperadas) y la igualdad final.
2. Si la puerta de cobertura debe poder retomarse (`update --resume`) o exigir el PDF antes de parsear.
3. #16 sigue abierta; no hay `closes #16` en el commit.
