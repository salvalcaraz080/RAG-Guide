# S18 · Decisions 3 — Fallos de verificación y estructura

Rama `s18-corpus-completo`, sobre `a9f1d2a`. **Coste LLM real: 0 USD.** Sin red. Medición en
`data/diagnostics/s18b2/` (la pasada completa de `full_pass`, reutilizando el `parse_ready/` de una
primera pasada `s18b` hecha antes de rehacer una reparación; la conversión `.doc` es determinista).
Avanza #14; no la cierra.

## Tarea 0 · Remate del diagnóstico

`documents.csv` gana `requirements` (todos los parseados) junto a `requirements_with_id`, y
`summary.json` y el RUNBOOK nombran las dos. En `s18b2`: **31.304** requisitos parseados, **13.544**
con UID (la misma cifra que en `s18`). Con test.

Dos correcciones más al **diagnóstico** (no al parser), porque la métrica de `s18` sobrecontaba:
«sección vacía» ya no cuenta una cláusula cuyo único contenido es una tabla (aplanada o de
referencias; su chunk la cita) ni el marcador `<<deleted>>` del propio documento. Por eso las
vacías pasan de 295 a 39 sin que el parser se mueva: 256 eran un artefacto de la métrica.

## Tareas

### 1 · E-HB-10-12A — causa: **parser**
El handbook nombra sus títulos `cl:num` (nivel 1) y `cl:1`…`cl:4`; ninguno estaba enrutado, así que
ningún párrafo tenía sección contenedora y todo se descartaba (67 tablas incluidas). Ese conjunto de
estilos **solo aparece en este documento** (barrido de los 171 DOCX; `cl:nonum` aparece en otros tres
y no se toca). Se añaden a `_HEADING_STYLES`. **Documentos que puede cambiar: E-HB-10-12A.**
Antes → después: 0 → 218 secciones, 0 → 304 chunks. `verify_parser` gana **`INV7`** (hard): un
documento sin ningún chunk citable no pasa.

### 2 · REC3 — causa: **fuente** (no se repara)
Los dos documentos (E-ST-50-05C Rev.2: 20 frente a 22; Q-ST-60-05C Rev.1: 26 frente a 28) tienen **una**
tabla dentro de un cuadro de texto, que Word guarda dos veces (`mc:Choice` y `mc:Fallback`). La
cuenta cruda contaba la copia. Recorrer cuadros de texto sería un camino nuevo, así que no se
implementa: el verificador ya no cuenta la copia `mc:Fallback` y avisa **en blando** (`REC3(soft)`)
de cada tabla en un cuadro de texto. El `sdt` sigue siendo REC3 duro (test existente intacto).
Contenido no recuperado: 1 tabla en cada uno de esos dos documentos.

### 3 · REC2 e INV3 — causa: **fuente** (regla en el verificador)
| Documento | Qué hay en el fuente |
|---|---|
| E-HB-20-01A | un `Heading 6` numerado «A»; ningún `Annex1` |
| E-ST-31-02C | 8 `Annex1` vacíos (espaciadores) |
| E-ST-50-02C | 3 `Annex1` con `numPr` directo en nivel 1: Word imprime `A.1`, `A.2`, `A.3` |
| Q-ST-70-54C, U-ST-20C | el `Annex1` «Bibliography», sin número |
| I-ST-30-10C (INV3) | la lista empieza en `B` (`B, C, D`) |

Reglas, no por documento: REC2 compara los `Annex1` **con texto y letra propia** del crudo con los
que el parser construyó con ese estilo. INV3 exige letras contiguas pero deja libre la inicial
(`INV3(soft)` si no empieza en `A`; un hueco sigue siendo duro). Fallos duros de verificación:
**8 documentos → 0**.

### 4 · Secciones vacías y numeración
- **Vacías** (39 en 20 documentos tras corregir la métrica). Todas del **fuente**: cláusulas
  «(reserved)» (E-ST-70-41C), títulos sin cuerpo (Q-HB-80-04A `4`) y anexos que son solo una figura (E-HB-20-20A). Q-HB-80-02 Part 2A (53) y
  Q-HB-80-04A (29): eran cláusulas de una sola tabla, no vacías. E-HB-32-23A: 14 → 1
  (`References` + tabla, y `<<deleted>>`).
- **Numeración** (80 en 18 documentos, sin cambio). Todas del **fuente**, de dos formas: (a) el
  título lleva un `numPr` directo con otro `numId` que el de su estilo (E-HB-11A: 14, E-ST-50-02C: 3,
  Q-ST-30-02C: 4…), y Word imprime lo que el motor de listas resuelve; (b) el documento se salta un
  nivel de título (E-HB-20-05A: 17, E-ST-34C: 10, E-ST-50-53C: 8): `Heading 5` bajo `Heading 3`.
  No hay nada que reparar en el parser; el número impreso es el de Word.
- **Pérdida real hallada por el camino — causa: parser.** Un `require:level2/3` sin requisito abierto
  se descartaba sin aviso (79 párrafos en 7 documentos: E-ST-10-11C 36, E-ST-20-40C 14, E-ST-70-41C 14,
  E-ST-34C 11, E-ST-10-24C 2, Q-ST-70-05C 1, Q-ST-70-12C 1). Casi siempre su lead-in es un párrafo
  normal («If the overall filtering … :»). **Reparación:** el sub-ítem pasa al cuerpo de su sección,
  en orden, **sin** inventar un requisito (una primera versión que los convertía en requisitos dejaba
  fragmentos de frase sin sujeto y se descartó). **Documentos que puede cambiar: los siete.**
  Esto **invierte `test_orphan_level2_ignored`**, que fijaba «se ignora en silencio»; no estaba
  documentado como decisión, pero lo señalo por si el chat prefiere revertirlo.

### 5 · ECSS-Q-ST-60-13C — solo diagnóstico
«Commercial EEE components». No usa `require:*`: su contenido normativo son **tablas de requisitos por
clase de componente** (secciones 4, 5 y 6; hasta 117 filas) más la convención de matriz de
aplicabilidad (§3.6). Esas tablas se aplanan y se citan como chunks de tabla con autoridad normativa
(46 tablas, 112 chunks); la «palabra shall» solo aparece en el texto de convenciones. Reconocer las
filas como requisitos sería un camino nuevo (parte de #15, troceo de tablas): **no se implementa**.

## Guardas

| Guarda | Resultado |
|---|---|
| **G1** contrato intacto | `corpus/manifest.yaml` sin cambios (`git diff` limpio); `data/processed/chunks.json` sin tocar, huella `ab3fce8b5cb1a0d4`; la BD no se abre (la pasada no la usa). **Cumplida** |
| **G2** solo cambia lo declarado | Cambian chunks de **8 documentos, exactamente los declarados**: E-HB-10-12A, E-ST-10-11C, E-ST-10-24C, E-ST-20-40C, E-ST-34C, E-ST-70-41C, Q-ST-70-05C, Q-ST-70-12C. Ninguno fuera. **Cumplida.** La lista la fijé por el barrido de huérfanos y el de estilos `cl:*` antes de rehacer la pasada, no antes de cada reparación por separado |
| **G3** sin pérdida | Los caracteres citables no bajan en ningún documento (8 suben, ver tabla) |
| **G4** los 26 vivos | Cambia **uno**: E-ST-70-41C, **0 añadidos, 0 quitados, 2 modificados** (sus dos chunks `::s0` de las cláusulas `6.11.10.2.5` y `6.22.12.2.5` ganan los sub-ítems que se perdían: +692 caracteres). Los otros 25, idénticos. Anticipo de S19: **1 de 26 documentos vivos se re-embebe, 2 chunks** |

### Antes → después de los documentos cambiados

| Documento | Chunks | Caracteres citables |
|---|---|---|
| E-HB-10-12A | 0 → 304 | 0 → 286.918 |
| E-ST-10-11C | 269 → 271 (+2 nuevos, 2 modificados) | 62.648 → 67.528 |
| E-ST-10-24C Rev.1 | 206 → 206 (1 modificado) | 72.768 → 72.887 |
| E-ST-20-40C | 505 → 505 (1 modificado) | 277.258 → 277.405 |
| E-ST-34C | 318 → 322 (+4) | 63.139 → 64.173 |
| E-ST-70-41C | 4.821 → 4.821 (2 modificados) | 1.167.671 → 1.168.363 |
| Q-ST-70-05C Rev.2 | 300 → 300 (1 modificado) | 126.679 → 126.695 |
| Q-ST-70-12C Rev.1 | 886 → 886 (1 modificado) | 204.080 → 204.184 |

Totales: **55.703 → 56.013 chunks** (+310), **7.562.280 → 7.651.161 tokens** estimados; coste de
embeber el corpus completo **0,153 USD**.

### Clases de fallo, `s18` → `s18b2` (documentos)

| Clase | `s18` | `s18b2` |
|---|---|---|
| `chunk:over_512_tokens` | 95 | 96 (E-HB-10-12A, recién recuperado) |
| `structure:empty_section` | 64 | 20 (métrica corregida) |
| `structure:numbering_anomaly` | 18 | 18 (fuente) |
| `chunk:oversized` | 17 | 17 |
| `verify:INV5` (blanda) | 8 | 8 |
| `verify:REC2` | 5 | 0 |
| `verify:REC3` | 2 | 2 (ahora blanda) |
| `verify:INV3` | 1 | 1 (ahora blanda) |
| `parse:empty_output` | 1 | 0 |
| **Resultado** | 47 limpios · 123 con avisos · 1 roto · 31 PDF | **60 limpios · 111 con avisos · 0 rotos · 31 PDF** |

Documentos con algún fallo **duro** de verificación: **8 → 0**.

## Para el chat
1. **Orfanos `require:level2/3` al cuerpo de sección** (invierte un test previo): confirmar o revertir.
   Si se revierte, E-ST-70-41C no se re-embebe.
2. **E-HB-10-12A** trae 304 chunks nuevos al corpus completo y ninguno es vivo; entrará con el
   re-embebido de todo.
3. Las 39 secciones vacías y las 80 anomalías de numeración restantes son del fuente: sugiero
   bajarlas a «informativas» en el diagnóstico y no tocarlas en el parser.
4. Q-ST-60-13C depende de cómo se trocen las tablas (#15), no de un marcado nuevo.
