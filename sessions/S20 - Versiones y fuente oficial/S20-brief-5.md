# S20 · Brief 5 — Cierre: veredictos, portada y limpieza

**Rama:** `s20-versiones-fuente`, sobre `cea1cf6`. Un commit, con push. **Issues:** ninguna nueva
cerrada. **Coste:** 0 USD.

## Veredicto del brief 4 (lo transcribe este commit)

- Brief 4: **ok**. El catálogo tiene 10 entradas en 4 áreas, aprobadas a ciegas (10 de 27). #97 recoge las
  17 rechazadas.
- UAT: **q1 `partial`**, **q2 `ok`** y **q3 `ok`**. q2 y q3 se sirven del catálogo con enlace, página y
  figura. q1, por dos defectos de la portada: el texto dice que el corpus está «centred on space software»,
  y no es cierto con 202 documentos; y los 4 ejemplos destacados son todos de software, así que la portada
  no enseña la amplitud del corpus. Se arreglan abajo.

## Remates (portada)

1. **Texto de «What it covers»** (`frontend/presentation.py`). Sustitúyelo por este, literal, con el
   número de documentos dinámico como hoy:
   «{N} ECSS standards and handbooks across engineering, product assurance, management and
   sustainability. Answers are evaluated most thoroughly on space software (E-ST-40, Q-ST-80).»
2. **Destacados por área:** `featured` toma el primer ejemplo de cada área, en el orden del catálogo,
   hasta `FEATURED_EXAMPLES`. Si hay menos áreas que el tope, completa con los siguientes de cada área en
   rotación. Con el catálogo actual: un ejemplo de software, estructuras, materiales y entorno.
3. **El filtro por área no se pinta.** Con 10 ejemplos y 9 temas, una capa más no aporta. `show_areas`
   se queda en el código. Anótalo en §4.

## Limpieza — SOLO si Salva la ha aprobado en el chat

**Precondición, PENDIENTE:** son operaciones irreversibles y necesitan la aprobación de Salva. Si cuando
ejecutes este brief no hay una línea «aprobado por Salva el <fecha>» aquí debajo, **no borres nada**: haz
el resto del brief y deja la limpieza para un commit posterior.

**Aprobado por Salva el 2026-12-22** (en el chat, a las 20:16). Ejecútala en un commit de limpieza aparte, y
actualiza §0 de `ARCHITECTURE.md` (sin `rag_ecss_upd`).

Lo que se borraría:
- `data/processed.s18-26/`, `data/processed.s20-pre/`, `data/processed.s20-A/` y
  `data/processed.s20-pre-old/` (~1,9 GB);
- `data/catalog/catalog.s20-pre.json` y `data/source_assets/clause_pages.s20-3.json`;
- la base `rag_ecss_upd`;
- la rama `s19-corpus-servido`, local y remota (está mergeada).
Se conservan `data/diagnostics/s18c/pdf/`, `data/diagnostics/s20b2/` y `data/diagnostics/s20c/`
(evidencia citada en las decisions) y `data/embedding_cache/`.

## UAT

Captura de la portada a 1440 y 390 px, con axe. `verdict = pending`.

## Guardas

- **G0:** huella `b764629d9ae89e7d`, clave `9448c8a6b0a3a863`, **puerta `OPEN`**, `accepted.json` sin
  tocar, `catalog check` con 10 válidas.
- **G1:** la portada muestra 4 destacados de 4 áreas distintas.
- **G2:** `records check --closed S20` con 0 `pending` tras transcribir este veredicto. El UAT de este
  brief lo juzga el chat antes de la PR.
- **G3:** suite verde.

## Entregables

`S20-decisions-5.md`, `S20-uat-5.md`, `ARCHITECTURE.md` §0 (sin `rag_ecss_upd` si se borró, cifras
finales) y §4, `RUNBOOK.md` y `CHANGELOG.md` (entrada de S20).
