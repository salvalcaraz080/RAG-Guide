# S20 · Brief 2 — Prueba incremental real: Q-ST-80C Rev.1 → Rev.2

**Rama:** `s20-versiones-fuente`, sobre `443c612`. Un commit, con push. **Issues:** `closes #16`.
**Coste:** embeddings de los chunks de Q-ST-80C Rev.1 que no estén en la caché, ~0,01 USD. El paso a
Rev.2 debe costar **0**: sus vectores ya están en la caché. **Sin generación.**
**Tiempo:** dos `corpus.update` reales (~50 min cada uno) y cargas. Todo lo que pase de 5 min se lanza en
segundo plano y se reanuda, no se relanza.

## Veredicto del brief 1 (lo transcribe este commit)

- Brief 1: **ok**. Se aceptan las dos diferencias declaradas:
  - la atomicidad es de la carga entera, con el informe por documento;
  - la tolerancia de la caché es de 1e-4 por componente: los 2 textos repetidos de E-ST-32-11C tienen
    vectores originales que ya diferían entre sí.
- **Se mantiene «parsear todo»** en `corpus.update`. 50 minutos para algo que ECSS hace unas pocas veces
  al año es asumible, y lo que no se puede volver a pagar (los embeddings) ya está resuelto. *Gatillo
  para parsear solo los cambiados:* un cliente que actualice con frecuencia o un tiempo que bloquee una
  sesión.
- `compare_databases.py`, aunque no se pidió, se acepta: es la herramienta de este brief.

## Objetivo

Ejercitar el camino real de `corpus.update` con una revisión publicada de verdad, comprobar que solo se
paga lo que cambia y que el estado final es igual al servido, y medir qué le haría la actualización a la
evaluación aceptada (la decisión abierta del plan).

## Decisiones cerradas

**1 · Remates del brief 1, antes de la prueba:**
- `identity.revision_of` devuelve el sufijo completo de la revisión: `Rev.1 Corr.1`, `Rev.2 Corr.1`. Un
  corrigendum es una publicación nueva y `revision` tiene que distinguirla. No cambian `doc_id`,
  `doc_id_cite` ni `chunk_id`: compruébalo.
- `.claude/settings.local.json` a `.gitignore`.

**2 · Metadatos en la servida.** Una carga por presencia contra `rag_ecss_202` rellena `pub_date`,
`source_url` y la `revision` corregida. Es la ruta de producción, y el brief 3 la necesita. Esperado:
**0 chunks insertados, actualizados o borrados**; solo cambian filas de `documents` y del historial.
`bootstrap` no se toca: la carga es explícita y queda en el RUNBOOK. Puerta `OPEN` después.

**3 · Copia de seguridad de los artefactos.** Antes de la prueba, `data/processed/` se copia a
`data/processed.s20-pre/`, y también `corpus/manifest.yaml`.

**4 · Q-ST-80C Rev.1.** El `.docx` está en
`https://ecss.nl/wp-content/uploads/2017/04/ECSS-Q-ST-80C-Rev.1(15February2017).docx` (página:
`https://ecss.nl/standard/ecss-q-st-80c-rev-1-software-product-assurance-15-february-2017/`). Descárgalo
con el downloader y su `check_link_identity`, sin tocar el scraper. Que el inventario no traiga los
enlaces de las sustituidas es un hueco del scraper: abre una issue `watch` y no lo arregles aquí.

## Prueba, sobre `rag_ecss_upd`

**Paso A · hacia atrás.** Manifiesto con Q-ST-80C Rev.1 como vigente (`revision`, `pub_date`,
`source_url` de Rev.1) y `corpus.update` real. Esto simula el estado anterior a la publicación.

**Paso B · la publicación.** Manifiesto restaurado (Rev.2) y `corpus.update` real. Esto es la prueba.

Informa de cada paso: el `update_summary` completo, los chunks de Q-ST-80C por categoría (insertados,
actualizados, borrados e iguales, y entre los actualizados, cuántos solo se desplazaron de sufijo
posicional con el mismo texto), los aciertos de caché y las peticiones de embedding, la huella y el
tiempo.

## Medida para la decisión abierta (sin generación)

Con el arnés de retrieval y `defaults`, las 51 consultas de v4 contra `rag_ecss_upd` **en el estado
del paso A y en el del paso B**:
- **D1:** cuántas consultas cambian su conjunto de cláusulas entregadas, por consulta, separando el
  CORE (29) del resto.
- **D2:** pares nuevos (documento, cláusula) entregados en un estado y sin juicio en el golden set.
- **D3:** citas de evidencia del golden set sobre Q-ST-80C que no casan literalmente en ningún chunk de
  Rev.1. Es lo que habría que remapear.
- **D4:** cláusulas de Q-ST-80C juzgadas en v4 que no existen en Rev.1.

No apliques la regla del plan: los números van al chat y la decisión la toma el chat.

## Guardas preregistradas

- **G0 · Lo servido:** `rag_ecss_202` cambia solo en `documents` y en el historial (decisión 2), con
  69.158 chunks y huella `b764629d9ae89e7d`. `accepted.json` sin tocar. **Puerta `OPEN`.**
- **G1 · Coste:** el paso B hace **0 peticiones de embedding**. El paso A, solo las de textos de Rev.1
  ausentes de la caché, y ninguna de otro documento.
- **G2 · Solo se toca Q-ST-80C:** en los dos pasos, 0 chunks insertados, actualizados o borrados en los
  otros 201 documentos.
- **G3 · Igualdad final:** tras el paso B, `compare_databases` entre `rag_ecss_upd` y `rag_ecss_202`
  da igualdad total en documentos, chunks, vectores (tolerancia 0) y huella. Única diferencia admitida:
  en `rag_ecss_upd` el historial tiene además la fila de Rev.1 `superseded` con `superseded_by` = Rev.2,
  y la de Rev.2 `active`.
- **G4 · Artefactos restaurados:** tras el paso B, `data/processed/` igual a `data/processed.s20-pre/`
  (huella y `chunks.json`; vectores con la tolerancia de 1e-4 del brief 1) y `manifest.yaml` igual al
  original.
- **G5 · Suite verde**, con un test para `revision_of` y los corrigenda.

Si una guarda falla, no se itera: el porqué y se para.

## Entregables

- Código, tests, `ARCHITECTURE.md` (§0 si cambia una cifra) y `RUNBOOK.md` (la actualización real con
  sus tiempos, y la carga de metadatos), `CHANGELOG.md`.
- `S20-decisions-2.md` con la tabla de cada paso y D1 a D4.
- Sin UAT: nada visible cambia.
- `data/processed.s20-pre/` y `rag_ecss_upd` se quedan hasta el cierre de la sesión.
