# S20 · Brief 1 — Versiones: historial de revisiones, caché de vectores y carga por presencia

**Rama:** `s20-versiones-fuente`, desde `main` (`a920362`). Un commit, con push. **Issues:** avanza
#16 (se cierra en el brief 2). **Coste:** 0 USD. Ninguna llamada a embeddings ni al modelo.

**Precondición, cumplida:** Salva aprobó en el chat, el 2026-12-18, descongelar `corpus/`.

**Arrastre de S19:** la limpieza de los ejemplos de uso ya está en `a91fc5e`, sobre la rama de S19, que
no se va a volver a mergear. Al crear `s20-versiones-fuente` desde `main`, haz `cherry-pick` de
`a91fc5e` como primer commit, tal cual y separado del commit del brief.

## Objetivo

Que el pipeline pueda incorporar una revisión nueva de un documento pagando solo lo que cambia, y que
la base quede igual que si se hubiera reconstruido. Este brief construye el camino y lo prueba
reconstruyendo la base servida. La revisión real entra en el brief 2.

## Decisiones cerradas

**1 · Revisión y estado en el manifiesto.** Cada entrada de `corpus/manifest.yaml` lleva su revisión
(`revision`), fecha de publicación (`pub_date`) y `source_url` (la página de ecss.nl de esa revisión,
del inventario). `status` ya existe. Se derivan del inventario con `corpus.manifest` y desde ahí manda
el manifiesto, como hoy. Comprueba que `corpus_version` cambia cuando cambia solo la revisión de un
documento. Si no cambia, el digest pasa a incluirla.

**2 · Una revisión activa por documento canónico.** `documents` y `chunks` guardan solo la vigente.
Migración nueva:
- en `documents`: `revision`, `pub_date`, `source_url`;
- tabla de historial de revisiones: documento canónico, `doc_id_cite`, revisión, fecha, `source_url`,
  estado (`active` / `superseded` / `withdrawn`), sustituida por y cuándo. Sin chunks.
Rellena el historial con los 202 activos. Las sustituidas del inventario no se cargan en masa: entran
cuando una actualización las sustituye.

**3 · Caché de vectores por contenido.** Clave: `sha256(embed_text)` + modelo + dimensiones. Se
siembra desde `data/processed/embeddings.json` y `chunks.json` sin llamadas. `embed_all` solo embebe lo
que falta en la caché y escribe `embeddings.json` con el mismo formato y orden que hoy, para que nada
aguas abajo cambie. `--check` sigue funcionando. Formato y sitio de la caché, a tu criterio, dentro de
`data/` (fuera de git, como el resto).

**4 · Carga que reconcilia por presencia.** Por documento y en una transacción: inserta lo nuevo,
actualiza lo cambiado y **borra** los chunks del documento que no están en el artefacto. Un documento
que desaparece del manifiesto sale de `documents` y `chunks` y queda en el historial con su estado.
La carga informa, por documento, de cuántos chunks inserta, actualiza, borra y deja igual. Desaparece
el aviso «lo almacenado no coincide con lo ingerido» y el `TRUNCATE` manual del RUNBOOK.

**5 · Comando de actualización incremental.** Un solo punto de entrada (por ejemplo
`python -m corpus.update`) que, a partir del manifiesto, procesa los documentos cuyo fichero fuente
cambió, re-trocea, embebe contra la caché y carga reconciliando. Imprime al final: documentos tocados,
chunks por categoría, llamadas de embedding y huella nueva. `--dry-run` sin escribir en la base.
Si saltar el parseo de los documentos sin cambios complica el código, parsea todo: el parseo no cuesta
dinero. Lo que no se puede volver a pagar son los embeddings. Decláralo en las decisions.

## Prueba (sin coste)

**P1 · Caché completa.** Sembrada la caché, `embed_all` sobre el `chunks.json` actual hace **0
llamadas** y produce un `embeddings.json` igual al actual. Tolerancia declarada si no es bit a bit.

**P2 · Reconstrucción.** Base de trabajo nueva, `rag_ecss_upd`, en el mismo Postgres. Carga desde cero
con el camino nuevo. Comparar con `rag_ecss_202`: recuento de documentos y chunks, `chunk_id`, texto,
huella y vectores.

**P3 · Idempotencia y borrado.** Sobre `rag_ecss_upd`:
- carga dos veces seguidas: la segunda informa 0 insertados, 0 actualizados y 0 borrados;
- un artefacto de prueba en el que un documento pierde 3 chunks y gana 1: la carga borra 3, inserta 1
  y no toca otro documento;
- un manifiesto de prueba sin un documento: sale de `documents` y `chunks` y queda en el historial.
Al terminar, `rag_ecss_upd` vuelve a ser igual a la servida (P2). Se queda para el brief 2.

## Guardas preregistradas

- **G0 · Lo servido intacto:** `rag_ecss_202` sin cambios de datos (69.158 chunks, huella
  `b764629d9ae89e7d`). La migración nueva se aplica también a ella, sin tocar filas de `chunks`.
  `accepted.json` sin tocar. **Puerta `OPEN`** al terminar.
- **G1 · 0 llamadas a embeddings y 0 al modelo** en todo el brief.
- **G2 · P2:** igualdad total entre `rag_ecss_upd` y `rag_ecss_202`.
- **G3 · P3:** los recuentos exactos de arriba.
- **G4 · Suite verde**, con tests de contrato nuevos para la reconciliación (inserta, actualiza, borra,
  igual) y para la caché (acierto, fallo, cambio de modelo invalida).

Si una guarda falla, no se itera: el porqué y se para.

## Entregables

- Código, migración y tests; `ARCHITECTURE.md` (§0 si cambia una cifra, §5 la carga y la caché),
  `RUNBOOK.md` (el camino incremental y la retirada del `TRUNCATE` manual) y `CHANGELOG.md`.
- `S20-decisions-1.md` en `RAG-Guide/sessions/S20 - Versiones y fuente oficial/`.
- Sin UAT: el brief no cambia nada visible.
