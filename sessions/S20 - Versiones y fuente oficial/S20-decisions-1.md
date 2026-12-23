# S20 · Decisiones del brief 1 — versiones: historial de revisiones, caché de vectores y carga por presencia

**Estado:** hecho. Coste real:
**0 USD**: 0 llamadas a embeddings y 0 al modelo. Rama `s20-versiones-fuente`, un commit.

## Rama
Creada desde `origin/main` (`b890fd4`), no desde `a920362`: la PR #90 ya había llevado `a91fc5e` a `main`,
así que el `cherry-pick` habría quedado vacío y no se hizo. El commit del brief va solo.

## Lo que se hizo

1. **Manifiesto.** Cada entrada lleva `revision`, `pub_date` (ISO) y `source_url`, derivados del inventario
   con `corpus.manifest` (`revision` sale de `identity.revision_of`). Se regeneró `manifest.yaml`: el diff
   son 606 líneas añadidas y ninguna cambiada. **`corpus_version` no cambia** (`2026-11-29.3d76e696`): la
   revisión ya forma parte del `doc_id` que digiere, y un test fija que `ECSS-Q-ST-80C Rev.1` y `Rev.2`
   dan versiones distintas. No hizo falta cambiar el digest, que habría movido la clave de salida.
2. **Migración `0009_document_revisions`.** `documents` gana `revision`, `pub_date` y `source_url`; tabla
   `document_revisions` (documento canónico, `doc_id_cite` único, revisión, fecha, página, estado
   `active|superseded|withdrawn`, `superseded_by`, `ended_at`), sin chunks, con un **índice único parcial**
   que impide dos activas del mismo documento. Se rellena **en la propia migración, en SQL**, desde lo que la
   base ya tiene: 202 filas activas y `revision` sacada de `doc_id_cite`. `pub_date` y `source_url` quedan
   `NULL` hasta la siguiente carga (la base no los tiene y una migración no debe leer el manifiesto).
   Aplicada a `rag_ecss_upd` y a `rag_ecss_202`, sin tocar `chunks`.
3. **Caché de vectores** (`corpus/vector_cache.py`). Formato: un directorio por modelo y dimensiones en
   `data/embedding_cache/` con **segmentos que solo se añaden** (`seg-NNNN.npy` + `.json` con las claves),
   para que nada se reescriba y un corte no deje una caché a medias. El primer vector guardado de un texto
   es el que lee toda corrida posterior. `embed_all` envía solo los textos ausentes (un texto repetido, una
   vez), ensambla `embeddings.npy` y el sidecar en el formato y el orden de siempre, y `--check` no cambia.
   `--seed-cache` la llena desde los artefactos y se niega si están desfasados o son de otro modelo.
4. **Carga que reconcilia por presencia** (`app/services/ingestion.py`). Por documento y **dentro de una sola
   transacción para toda la carga** (así lee el brief «por documento y en una transacción»: el informe es por
   documento, la atomicidad es de la carga entera): inserta, actualiza y borra; compara texto, metadatos y
   vector (exacto en `float32`); `input_fingerprint` **no** cuenta como cambio y se vuelve a sellar en bloque
   (si no, cualquier actualización marcaría las 69.158 filas como cambiadas). Un documento que sale del
   manifiesto sale de `documents`/`chunks` y queda `withdrawn`; una revisión sustituida, `superseded`.
   Desaparecen el aviso `stale_rows_present` y el `TRUNCATE` manual del RUNBOOK. `ingest(preview=True)` lee y
   cuenta sin escribir.
5. **`python -m corpus.update [--dry-run]`.** Encadena `build_parse_ready`, `parse_all`, `chunk_all`,
   `coverage_gate`, embeddings contra la caché y carga por presencia; al final imprime `update_summary`
   (documentos tocados y retirados, chunks por categoría, textos, aciertos y peticiones de embedding, huella).
   `--dry-run` parsea y trocea en una carpeta temporal, mide la caché y cuenta contra la base sin escribir
   artefacto, vector ni fila. **Decisión que el brief pedía declarar: parsea todos los documentos** en lugar
   de detectar los cambiados. Saltar los sin cambios obligaba a tocar `parse_all`, que reemplaza `processed/`
   entero o nada, y el parseo no cuesta dinero. **Sí cuesta tiempo**: ver la nota de tiempos.
6. **`corpus/diagnostics/compare_databases.py`** (no pedido, mínimo): la comparación de P2 (documentos, ids de
   chunk, filas, huella, vectores con tolerancia, etiquetas de tabla, historial) como herramienta, porque el
   brief 2 mide exactamente lo mismo. No escribe nada.

## Pruebas

**P1 · caché completa.** Sembrada con los artefactos (69.137 claves únicas: hay 16 textos repetidos, 21
chunks), `embed_all` sobre el `chunks.json` actual hace **0 peticiones** (`texts` 69.158, `cache_hits`
69.158) con una clave de OpenAI inválida, y escribe un `embeddings.json` **idéntico byte a byte**. El
`embeddings.npy` no lo es en **2 filas de 69.158** (`ECSS-E-ST-32-11C#C::t2` y `#C::t6`, textos repetidos
cuyos vectores originales diferían entre sí por no determinismo de la API): diferencia máxima **6,1e-5** por
componente, coseno 1 − 1,2e-7. **Tolerancia declarada: 1e-4 por componente.** Tras medirlo se restauró el
`embeddings.npy` original, para que los artefactos sigan siendo exactamente lo que sirve la base.

**P2 · reconstrucción.** `rag_ecss_upd` (base nueva en el mismo Postgres) cargada desde cero con el camino
nuevo, 17 min (el coste es el `INSERT` de 69.158 filas con vector). Comparada con `rag_ecss_202`:

| | `rag_ecss_upd` | `rag_ecss_202` |
|---|---|---|
| documentos | 202 | 202 |
| chunks | 69.158 | 69.158 |
| `chunk_id` solo en un lado | 0 | 0 |
| filas de chunk distintas (texto, tipo, autoridad, cláusula, uid, `oversized`, huella, metadatos, `lexical_length`) | 0 | |
| vectores distintos | 0 (diferencia máxima 0,0; tolerancia 0) | |
| huella | `b764629d9ae89e7d` | `b764629d9ae89e7d` |
| etiquetas de tabla, historial | iguales | |

**Matiz que hay que decir:** las filas de `documents` difieren en dos columnas, `pub_date` (201 de 202; una
no tiene fecha en el inventario, `ECSS-Q-ST-20-10C`) y `source_url` (202): `rag_ecss_upd` las trae del
manifiesto y la servida las tiene `NULL`, porque G0 impide recargarla. Es lo único que difiere, y es una
columna nueva, no un dato del corpus. Se rellenan en la servida con la siguiente carga (ver «Para el brief 2»).

**P3 · idempotencia y borrado**, sobre `rag_ecss_upd`:
- **Dos cargas seguidas:** la segunda, **0 insertados, 0 actualizados, 0 borrados, 69.158 iguales**,
  202 documentos sin tocar (4 min 35 s: lee todos los vectores para compararlos).
- **Un documento pierde 3 chunks y gana 1** (`ECSS-Q-ST-80C`, 533 chunks): **3 borrados, 1 insertado, 530
  iguales**, los otros 201 documentos sin tocar. La carga del artefacto completo lo deshace: 3 insertados,
  1 borrado.
- **Un manifiesto sin un documento** (`ECSS-E-AS-11C`, 17 chunks): **sale de `documents` y `chunks`** (17
  borrados) y queda `withdrawn` con `ended_at`; al volver, `active` otra vez.
- **Extra, para ejercitar el SQL del historial contra Postgres y no solo su forma:** una revisión nueva
  simulada (`Rev.2` → `Rev.3`) deja `Rev.2` `superseded` con `superseded_by` = `Rev.3` y `Rev.3` `active`;
  el índice parcial no protestó, porque se cierra la anterior antes de abrir la nueva. La fila de prueba
  `Rev.3` se borró de `rag_ecss_upd` a mano al terminar.
- **`rag_ecss_upd` ha vuelto a ser igual a la servida** (comparación final: lo de P2, con la sola diferencia
  de `pub_date` y `source_url`). Se queda para el brief 2.

**`corpus.update --dry-run`, entero, contra `rag_ecss_upd`:** parseó los 202 documentos (0 fallos), troceó,
pasó la puerta de cobertura (202 documentos, 0 bajo su suelo, 1 excepción declarada) y contó contra la base:
**huella `b764629d9ae89e7d`, la misma que los artefactos servidos** (el reparseo es determinista), 69.158
textos, 69.158 aciertos de caché, **0 peticiones de embedding**, **0 insertados, 0 actualizados, 0 borrados,
69.158 iguales**, ningún documento tocado. Con la clave de OpenAI inválida. **50 min** de reloj, de los que
42 son el parseo (con la máquina compartida con las cargas a Postgres): es lo que cuesta «parsear todo». Si el
brief 2 la quiere más corta, la salida es que `parse_all` acepte una lista de documentos; la caché no se toca.
La orquestación y `embed_and_load` (la ruta sin `--dry-run`) están cubiertas por tests de contrato; **la ruta
real de `update` no se ha ejecutado** (habría reescrito `data/processed/`), y es lo primero que ejercerá el
brief 2.

## Guardas
- **G0 · servida intacta:** `rag_ecss_202` con 69.158 chunks, 202 documentos y huella `b764629d9ae89e7d`;
  migración `0009` aplicada, sin tocar filas de `chunks` (ni `documents`); `accepted.json` sin tocar;
  puerta **`OPEN`**; `/api/v1/standards` y `/health` responden. La pila no se ha recreado ni reconstruido.
- **G1 · 0 llamadas a embeddings y 0 al modelo:** las corridas de embedding fueron con una clave inválida y
  dieron `embedded 0`, `provider_requests 0`.
- **G2 · P2:** igualdad en todo lo que el brief enumera; difieren las dos columnas nuevas de `documents`
  descritas arriba.
- **G3 · P3:** recuentos exactos (0/0/0; 3 borrados y 1 insertado sin tocar otro documento; documento fuera
  del manifiesto, fuera de la base y en el historial).
- **G4 · suite:** ver «Verificación».

## Para el brief 2 y para el chat
1. **La servida aún no tiene `pub_date` ni `source_url`.** `bootstrap` no recarga si la huella coincide, así
   que `init` no los rellenará. Hace falta una carga explícita contra la servida (o que `bootstrap` también
   mire que no falten) antes del brief 3. No lo hice: es tocar la servida y una decisión de arranque.
2. **`Rev.1 Corr.1` y `Rev.2 Corr.1`** (`ECSS-E-ST-32-10C`, `ECSS-Q-ST-70-26C`): `revision_of` solo ve el
   sufijo `Rev.N` final y devuelve `""`. Coincide con la identidad existente; si importa, es del chat.
3. **`rag_ecss_upd` no es la servida con la API:** la imagen de la API en marcha es la anterior a esta rama
   y no se ha reconstruido. En el siguiente `init`, `bootstrap` reaplica los permisos de solo lectura sobre
   `document_revisions`.
4. **Carga desde cero: 17 min**, de reconstrucción completa; un no-op, 4,5 min. La actualización real del
   brief 2 solo escribe lo que cambia, pero **lee todos los vectores para comparar**: ese es el suelo.
5. `tests/app/test_deadline.py::test_a_model_slower_than_the_deadline_is_cut_and_its_attempt_cancelled`
   falló una vez con la máquina cargada por las cargas a Postgres y pasa en aislamiento y en la corrida
   limpia: es sensible al reloj, no a este cambio.

## Verificación
`ruff check .` limpio; `pytest` **2452 passed** (8 `real_llm` deseleccionados); `accepted.py gate` **OPEN**.
Tests nuevos de contrato: caché (acierto, fallo, cambio de modelo o dimensiones, segmento ajeno), `embed_cached`
y `seed_cache`, reconciliación (inserta, actualiza, borra, igual; vista previa sin escritura), historial de
revisiones, filas de `documents`, `corpus.update`, comparación de bases, manifiesto y esquema.
