# S20 · Brief 2b — Un texto, un vector; comprobación previa y paso B

**Rama:** `s20-versiones-fuente`, sobre `71d80bd`. Un commit, con push. **Issues:** `closes #16`.
**Coste:** 0 USD. La caché ya tiene todos los vectores de Rev.2 y de Rev.1. Embeddings de consulta del
arnés, < 0,001 USD. **Sin generación.** Pasadas de más de 5 min, en segundo plano.

## Veredicto del brief 2 (lo transcribe este commit)

- Brief 2: **partial**. La parada por G2 fue correcta: es la contradicción entre «vectores con tolerancia
  0» y la caché de un vector por texto. Se aceptan el remate de `revision_of`, la carga de metadatos en la
  servida, la copia de seguridad, la descarga de Rev.1 y la issue #91.
- **D1 a D4 bastan para cerrar la decisión abierta** (está en el plan): se usa la servida como sustituto
  del estado B. No hace falta volver a medir tras el paso B.
- El paso A no fue una pasada limpia de `corpus.update`. Se acepta como estado de partida: lo que se
  prueba es el paso B.

## Decisiones cerradas

**1 · Un texto, un vector.** La caché es la fuente de los vectores, y dos chunks con el mismo
`embed_text` llevan el mismo vector. La carga sigue comparando en `float32` exacto, sin tolerancia: una
tolerancia en la carga dejaría sin escribir cambios reales pequeños.
- Se regenera `data/processed/embeddings.*` desde la caché. Cambian 2 filas: `ECSS-E-ST-32-11C#C::t2` y
  `#C::t6`.
- Carga por presencia contra `rag_ecss_202`. Esperado: **2 actualizados**, esas dos, y 69.156 iguales.
- Se rehace `data/processed.s20-pre/` desde los artefactos nuevos.
*Alternativa descartada:* tolerancia de 1e-4 en la carga y en `compare_databases`. Es más simple hoy,
pero hace que «igual» signifique «casi igual» en todas las pruebas futuras.

**2 · Comprobación previa en `corpus.update`.** Antes de parsear, comprueba que cada documento del
manifiesto tiene su fuente en `data/raw/` y el texto de su PDF en `data/pdf_text/` (lo que necesita la
puerta de cobertura). Si falta algo, sale en segundos con la lista. Sin `--resume`. La descarga sigue
siendo un paso aparte, del RUNBOOK.

## Prueba

**Paso B · la publicación.** Manifiesto original (Rev.2) y **`corpus.update` real, de una sola pasada y
sin completar a mano**, sobre `rag_ecss_upd` en el estado A. Informa con la misma tabla que el paso A.

## Guardas preregistradas

- **G0 · Lo servido:** `rag_ecss_202` cambia solo en los 2 vectores de la decisión 1. Huella
  `b764629d9ae89e7d`, `accepted.json` sin tocar y **puerta `OPEN`**. Retrieval con `defaults` de las 51
  consultas antes y después del cambio: **mismas cláusulas entregadas y en el mismo orden** en las 51.
- **G1 · Comprobación previa:** con un manifiesto de prueba al que le falta el PDF de un documento, sale
  con error en menos de 1 min y nombra el documento. Hay test de contrato.
- **G2 · Coste y alcance del paso B:** **0 peticiones de embedding**. 0 chunks insertados, actualizados
  o borrados fuera de Q-ST-80C. `documents_touched` = solo Q-ST-80C.
- **G3 · Igualdad final:** `compare_databases` entre `rag_ecss_upd` y `rag_ecss_202` da igualdad total
  en documentos, chunks, vectores (tolerancia 0) y huella. Única diferencia admitida: el historial de
  `rag_ecss_upd` tiene además Rev.1 `superseded` con `superseded_by` = Rev.2, y Rev.2 `active`.
- **G4 · Artefactos:** tras el paso B, `data/processed/` byte a byte igual al nuevo
  `data/processed.s20-pre/`, y `manifest.yaml` igual al original.
- **G5 · Suite verde.**

Si una guarda falla, no se itera: el porqué y se para.

## Entregables

- Código, tests, `ARCHITECTURE.md` (§5: la invariante «un texto, un vector»), `RUNBOOK.md` (la
  comprobación previa y el tiempo real del paso B) y `CHANGELOG.md`.
- `S20-decisions-2b.md`.
- `rag_ecss_upd`, `data/processed.s20-pre/` y `data/processed.s20-A/` se quedan hasta el cierre.
