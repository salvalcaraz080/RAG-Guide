# S20 · Decisions — Brief 4 (parcial: hasta la parada tras `export`)

Estado: **parado tras `export`**. Falta el veredicto a ciegas del chat, `approve`, el UAT de la portada, el §0
del catálogo, el CHANGELOG y el commit (un solo commit por brief, todavía sin hacer).

## Veredicto del brief 3, transcrito
`S20-3-q1` ok, `S20-3-q2` ok, `S20-3-q3` partial en `records.jsonl`; `records check --closed S20`: 0 pending.

## Remates
1. **Página solo con título.** `find_pages` no da página a una cláusula sin título; la tabla se rehízo
   (`corpus.pages` + `app.services.source_assets`, sin embeddings, copia previa en
   `data/source_assets/clause_pages.s20-3.json`) y `PAGE_SHOWN = True`. **Se muestran 26.150 páginas**
   (de 28.666 cláusulas citables; 132 ambiguas, 2.384 sin página, 222 sin título). Frontend reconstruido.
2. **Issues `watch`:** #94 (índice descarta requisitos numerados), #95 (4.999 figuras de origen PDF sin
   imagen), #96 (PUA). **PUA contado: 6.824 de 69.158 chunks, en 64 documentos** (sin arreglar).

## Catálogo
- **Áreas** (por tema, `AREAS` en `scripts/catalog.py`): software = lifecycle, criticality, verification,
  assurance, documentation, reuse, metrics, configuration; **structures** = strength (q33, q30, q44),
  dynamics (q35, q31), mechanisms (q34); **thermal** = thermal (q37, q39); **materials** = materials (q40,
  q45, q41); **environment** = environment (q43, q42); **project** = phases (q38). 15 temas, 27 candidatas.
  Se mantiene «como mucho dos por tema».
- **G0:** huella `b764629d9ae89e7d`, `output_key` `9448c8a6b0a3a863`, puerta `OPEN`, `accepted.json` intacto.
- **G1 · Coste:** una pasada. `candidates_20261222T141331Z.json` registra **0,0743 USD** de 24 respuestas; las
  3 candidatas que fallaron también hicieron su llamada (≈0,01 USD más, no registrada): total ≈0,09 USD, bajo el tope de 0,30.
- **Fallaron 3 candidatas, no se relanzan:** **q06, q39 y q40**, todas con
  `UnicodeEncodeError: 'charmap' codec can't encode character '\u2010'` (guion Unicode al escribir en la consola
  cp1252 de Windows al registrar la respuesta). Causa: el entorno de ejecución del script, no el sistema ni
  la respuesta. Consecuencia: criticality queda con q23 sola, thermal con q37 sola, materials con q45 y q41.
  Un relanzamiento con `PYTHONIOENCODING=utf-8` (≈0,01 USD) es decisión del chat.
- **G2 · Puerta:** **24 de 27 la pasan** (ninguna generada fue rechazada por la puerta; las
  3 restantes son los fallos de arriba). 10 `answered`, 14 `partial` (el `partial` se acepta o no en la revisión).
- **Exportadas:** 24 en `data/catalog/review/20261222T141331Z/` (q02 q04 q07 q09 q11 q12 q15 q19 q21 q23 q25
  q26 q30 q31 q33 q34 q35 q37 q38 q41 q42 q43 q44 q45), con `verdicts.json` en `pending`. Áreas presentes:
  software 12 (q02 q04 q07 q09 q11 q12 q15 q19 q21 q23 q25 q26), structures 6, materials 2, environment 2, thermal 1, project 1 (G3 pide ≥10 ofrecidas en ≥4 áreas: alcanzable).

## Pendiente
Veredicto del chat (subagente nuevo, tandas de ≤8) → `verdicts.json` → `scripts.catalog approve` + `check` →
UAT de portada (1440/390 px) y una pregunta servida del catálogo → `S20-uat-4.md`, §0 de ARCHITECTURE, CHANGELOG → commit y push (`closes #88`).
Suite: 2.528 pasados; `ruff` limpio.

---

## Tras la parada (2026-12-22): segundo tramo, parado tras exportar q06/q39/q40

- **Veredicto a ciegas de las 24** (ya en `verdicts.json`): 9 `approve` (q02 q12 q19 q23 q25 q33 q34 q41 q43), 15 `reject`.
- **`approve` de las 9 y `check`:** catálogo escrito con 9 entradas, **9 ofrecidas**; `check`: 9 entradas, **0 no válidas**.
  Copia del catálogo anterior en `data/catalog/catalog.s20-pre.json`. Áreas hoy: software 5 (q02 q12 q19 q23 q25),
  structures 2 (q33 q34), materials 1 (q41), environment 1 (q43).
- **Herramienta:** `approve` reemplazaba el catálogo entero; para sumar el segundo veredicto sin perder las 9 añadí
  `approve --add` (conserva las entradas ya aprobadas y recalcula «como mucho dos por tema»; con test). Y
  `generate --only q06 q39 q40` para relanzar solo esas tres.
- **Regeneración (una vez, `PYTHONIOENCODING=utf-8`):** q06, q39 y q40 **pasan la puerta** (las tres `partial`),
  **0,0116 USD**. Con las 24 de la primera pasada (0,0743) el coste registrado del brief es **0,0859 USD**
  (más ≈0,01 de las tres llamadas que fallaron la primera vez y no quedaron registradas): dentro del tope de 0,30.
- **Exportadas a `data/catalog/review/20261222T151244Z/`** (3 candidatas, `verdicts.json` en `pending`).
- **G0:** `output_key` `9448c8a6b0a3a863`, puerta `OPEN`, `accepted.json` sin tocar.
- **Issue #97** (milestone F2, sin `watch`): la puerta y `verified` aprueban lo que un revisor rechaza (15 de 24), con los motivos agrupados; remite a #46.
- Suite 2.529 pasados, `ruff` limpio.

**G3 hasta ahora:** 9 ofrecidas en 4 áreas. Para llegar a 10 hace falta que se apruebe al menos una de las 3; para
≥ 4 áreas basta con las actuales (thermal y criticality dependen de q39 y q06).

## Pendiente
Veredicto a ciegas de q06, q39 y q40 → `approve --add --folder data/catalog/review/20261222T151244Z` y `check` →
G3 → UAT de portada y pregunta servida del catálogo (`S20-uat-4.md`) → §0, CHANGELOG, commit y push (`closes #88`).

---

## Cierre (2026-12-22)

- **Veredicto del segundo tramo:** q06 `approve` (Salva lo aprobó), q39 y q40 `reject` (el revisor: q39 no da ningún
  valor de absortancia/emitancia; q40 deja la segunda mitad con un solo requisito). Se suman a los 15 de #97 (ahora 17 de 27).
- **`approve --add` y `check`:** catálogo de **10 entradas, 10 ofrecidas, 0 no válidas**.
- **G3:** pasa. 10 ofrecidas (mínimo 10) en **4 áreas** (software 6, structures 2, materials 1, environment 1; mínimo 4).
  `thermal` y `project` quedan sin ejemplo (q37, q38, q39 rechazadas): se reporta, no se rellena con peores.
- **Área de la portada:** el catálogo ya tiene 4 áreas pero el front no pinta el filtro (ver `S20-uat-4.md`).
- **Coste final:** 0,0859 USD registrados (+≈0,01 de las 3 llamadas fallidas). El UAT costó 0 (catálogo).
- **Stack:** reconstruido con el catálogo nuevo y dejado en producción, sano.
- **Guardas:** G0 (huella `b764629d9ae89e7d`, clave `9448c8a6b0a3a863`, `OPEN`, `accepted.json` sin tocar), G1, G2, G3 y G4 pasan.
