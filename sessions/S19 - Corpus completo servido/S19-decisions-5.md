# S19 · Decisiones del brief 5 — signos menos (#85) y re-embebido (cerrado, a la espera de veredicto)

**Estado:** todo hecho salvo lo que no me toca. Guardas G0–G6 en verde (G5 con a24 aceptado por el chat,
ver abajo). Gate `CLOSED`; la línea `accepted.py record` está lista y **no ejecutada**. Pendiente:
veredicto del chat sobre la UAT (7 registros `pending`) y aceptación de Salva. Brief 4 en `97d81e9`.

Aprobación de pago: Salva aprobó las dos operaciones (re-embebido y pasada) en esta sesión, a mi pregunta.

## Recuento

| Elemento Word | Total (todas las partes XML) | Documentos (cuerpo) | Decisión |
|---|---|---|---|
| `w:noBreakHyphen` | 10.970 (10.969 en el cuerpo) | 160 de 171 | → `-` (U+002D) en `corpus/docx_text.py` |
| `w:softHyphen` | 1.895 | 42 | se omite, como ya hacía; fijado con un test |

## Pipeline

`parse_all` (202/202, `identity_complete`) → `graph` (3.436 referencias, 2.973 aristas) → `report` →
`chunk_all` (**69.158 chunks**, 0 colisiones, huella **`b764629d9ae89e7d`**) → `coverage_gate` (0 bajo suelo,
la excepción de siempre, Q-ST-70-40C) → `embed_all` (69.158 vectores, 0 sobredimensionados, normas
0,9993–1,0007) → carga en `rag_ecss_202` (`stored_chunks` 69.158, 202 documentos, `non_citable` 0).

`verify_parser`: la primera pasada se cortó con la sesión; lo relancé aparte y terminó con código 0 y sin
ningún `fail` ni `error` en su salida (`data/diagnostics/s19e/verify.log`).

Copias hechas antes de escribir: `data/processed.s19-pre-hyphen/` y la base `rag_ecss_202_pre_hyphen`
(69.141 chunks, huella anterior).

## G0

`rag_ecss` (servida): 13.695 chunks, `ab3fce8b5cb1a0d4`, sin cambios; la API sigue sobre ella.
`accepted.json` sin cambios.

## G1 · Signos

- Las **11 ocurrencias de signo menos** de `S19-decisions-4.md`: **11 de 11 presentes**.
- Números de tabla o figura pegados: **1.573 → 3**; los 3 son números reales («Figure 93» de la
  especificación Serial ATA, «Table 65» de Goldstein).
- Identificadores ECSS pegados: **182 → 2**, ambos «ECSS‑Q‑ST‑30» escrito con `w:softHyphen` en una tabla de
  Q-ST-40-12C; se quedan como están por la decisión de omitir `softHyphen`.
- Guiones del Word en el texto de los chunks: 5.262. Otros 5.609 contextos están en texto que no es chunk
  (leyendas, índices, marcadores). **27 de 10.978 «perdidos»**, casi todos artefactos de mi comprobación
  (dos guiones seguidos en la ventana, o texto tachado de Q-ST-70-26C Corr.1, un documento con cambios
  revisados). No he podido confirmar uno a uno los 27: **reporto la cifra**.
- **«Ningún chunk cambia fuera de lo declarado»: no se cumple al pie de la letra.** Por chunk:
  64.490 iguales, 4.130 solo cambian los guiones, 17 chunks nuevos y **521 cambian de límite** (los guiones
  son tokens y la ventana de 512 se mueve en ese troceo). Por series (texto sin solape, sin contar
  guiones): 33.686 iguales, 3.443 iguales salvo guiones y **6 distintas, todas tablas** (ECSS-E-ST-34C B.1,
  B.2.1, B.2.2, B.2.4; E-ST-50-05C 6.2.2; Q-HB-30-01A 5.1.2). Las 6 difieren por celdas cuyo único
  contenido era un guion: ahora existen con su etiqueta (`|` y «Parámetro:» nuevos). Ningún texto
  desaparece. Lo dejo al juicio del chat.

## G2 · Citas

1.432 citas literales (1.272 del golden set, el resto de `graph_targets` y de la abstención):
**1.406 casan tal cual, 26 se remapean y 0 faltan.** Los 26 solo ganan guiones (23 del golden set y 3 de
abstención, a24 ×2 y a28; `graph_targets` solo cambia de huella). Se copian literales del texto nuevo
(`scripts/archive/s19_hyphen_remap.py`). Las claves de cláusula siguen todas en el export. **No cambia
ningún juicio.** Los tres ficheros llevan la huella nueva.

## Retrieval (v4, `defaults`)

`measurement_20261217-123700`: **INVALID, 12 pares sin juicio**. Con los pares contados como no
relevantes las cifras no se mueven: 51 consultas p@k 0,43, R@k 0,30, R@k normativo 0,33; las 29 de v3
0,47 / 0,35 (igual que antes).

Pares (`data/groundtruth/retrieval/annotation/pairs_20261217-123700.json`):

| Consulta | Cláusulas |
|---|---|
| q36 (5) | ECSS-Q-ST-30-11C §6.11.2, §6.14.2.1, §6.14.2.2, §6.15.2, §6.19.2 |
| q14 (3) | ECSS-E-ST-70-41C §7.4.1, §7.4.4.1; ECSS-E-ST-70C §E.2.1 |
| q09 (2) | ECSS-Q-ST-80C §6.2.6.5, §6.2.6.6 |
| q40 | ECSS-Q-ST-70-36C §D.1 |
| q47 | ECSS-E-HB-32-23A §6.2 |

## Coste

Re-embebido **0,2108 USD** (10.539.985 tokens). Generación: 0. Total del brief hasta ahora: 0,21 USD.

## Cierre de la parada del retrieval

1. **12 pares importados** (`pair_judgments_20261217-123700.json`, 0 relevantes) con `golden pairs`:
   «review list: 0». Nueva medición `measurement_20261217-140307`: **VALID**, 51 consultas p@k 0,43,
   R@k 0,30, R@k tope 0,48, R@k normativo 0,33, R@cand 0,46; las 29 de v3 0,47 / 0,35; latencia mediana
   416 ms; 0 sin juicio.
2. **G1 aceptada por el chat.** Las 6 series de tabla ganan celdas que solo tenían un guion (lo que
   arregla #85); los 521 cambios de límite son efecto del troceo por tokens.
3. **Revisión a mano de los 27 guiones «perdidos»:** 23 de 27 están en ECSS-Q-ST-70-26C Rev.1 Corr.1,
   cuyo Word tiene 132 `noBreakHyphen`, 56 de ellos dentro de texto borrado con control de cambios
   (`w:del`, p. ej. «MIL‑DTL‑…», «NASA‑STD‑…»), que el parser omite por diseño. Los otros 4 son artefactos
   de mi ventana de ±8 caracteres con guiones contiguos: «MIL‑STD‑883» está en
   ECSS-Q-ST-60-12C#10.2.4.3::r0 como «MIL-STD-883» y «glass-to-metal seal» en ECSS-E-HB-20-07A#6.2.2::s0
   con guiones. Casos mirados uno a uno: glass-to-metal, MIL-STD-883, IPA, «shall‑be determined», «two
   wires». **Ninguna pérdida real.**
4. **Repuntuación sin modelo:** `corpus/groundtruth/generation/rescore.py` (con
   `tests/corpus/test_generation_rescore.py`): relee las cláusulas guardadas por cada ejecución, aplica los
   juicios actuales y escribe `<artefacto>_rescored_<sello>.json` al lado, sin tocar el original; rechaza
   una huella distinta; si quedan pares sin juicio los exporta y sale con 3 sin escribir. La repuntuación
   es igual al artefacto que saldría de generar con los juicios ya hechos (test).

## Generación (`generation_20261217-150704`, repuntuada)

Pasada `defaults`, 3 pasadas, 51 consultas: 153 comparables, 0 errores, 0 respaldo, 241 llamadas,
**0,5862 USD**. Salió con 1 par sin juicio (q13, `ECSS-E-HB-31-01 Part 15A` §4.2); el chat lo juzgó **no
relevante**, se importó con `golden pairs` y se repuntuó con `rescore.py` sin volver a generar:
`generation_20261217-150704_rescored_20261217-164645.json` (el original queda intacto).

Global (51): recall **0,84** [0,82–0,85], precisión **0,79** [0,78–0,79], `verified` 1,00. Mediana 17,89 s,
p95 26,54 s, 0,00293 USD por turno juzgado (aceptada: 18,88 s / 28,76 s / 0,00305).

| Estrato | n | recall | precisión |
|---|---|---|---|
| names_standard | 2 | 0,77 | 0,73 |
| names_standard_xref | 4 | 0,76 | 0,75 |
| generic | 2 | 0,66 | 1,00 |
| paraphrase | 2 | 0,88 | 0,84 |
| comparative | 2 | 0,92 | 0,76 |
| cross_standard | 2 | 0,74 | 0,80 |
| multi_turn | 5 | 0,89 | 0,60 |
| graph_document_pointer | 2 | 0,94 | 0,52 |
| graph_drd | 3 | 1,00 | 1,00 |
| graph_applicability | 2 | 0,94 | 0,94 |
| graph_hierarchy | 2 | 0,88 | 1,00 |
| graph_by_name | 3 | 0,69 | 0,57 |
| graph_negative | 3 | 0,93 | 0,85 |
| formula | 3 | 0,90 | 0,86 |
| table_values | 3 | 0,67 | 0,67 |
| table_image | 1 | 1,00 | 0,33 |
| figure | 2 | 1,00 | 0,88 |
| new_domain (nuevo) | 3 | 0,76 | 1,00 |
| explanatory (nuevo) | 2 | 0,73 | 0,85 |
| multi_turn_topic_change (nuevo) | 3 | 0,73 | 0,75 |

(La tabla es del informe de la pasada, calculada antes de juzgar q13; la repuntuación solo mueve la q13
y el global de la comparación.)

### Doble `compare`

1. **Frente a la aceptada** (`generation_20261126-143609`, `--baseline-config defaults`, solo las 29
   consultas de v3): recall 0,87 → 0,87 (+0,00), precisión 0,85 → 0,81 (−0,04, media por consulta
   −0,04), `verified` 1,00; citas fuera de su afirmación 4,1 % → 3,4 %; 0 rechazos con citas; abstención:
   0 `answered`, 8 estables y 0 falladas. **PASS**. Informe `comparison_20261217-164756.md`.
2. **Frente a `generation_20261216-172710`** (brief 4, 51 consultas): recall 0,83 → 0,84, precisión
   0,79 → 0,79, `verified` 1,00; 0 rechazos con citas; abstención: 0 `answered`, **a24 run 1** (`partial`)
   falla de las 20 estables. Informe `comparison_20261217-164830.md` (sale exit 4 por a24, ver G5).
   Nota: el brief 4 se midió con 2 pares sin juicio (q13, q28), de modo que este delta no es exacto.

### Guardas

| Guarda | Resultado |
|---|---|
| G0 `rag_ecss` y `accepted.json` | `rag_ecss` 13.695 chunks, huella `ab3fce8b5cb1a0d4`; `accepted.json` sha256 `2cff84043d1dd8fd…` sin cambio; el API sirve `rag_ecss` |
| G1 signos | aceptada por el chat (11/11 signos menos; 3 números pegados reales; ver arriba) |
| G2 citas | 1.432 citas: 1.406 casan, 26 por remapeo, 0 faltan |
| G3 CORE vs aceptada | recall +0,00, precisión −0,04 (tope 0,05): **PASS** |
| G4 integridad | `verified` 1.175/1.175 = 1,00 (≥ 0,98); 0 rechazos con citas; 0 abstenciones `answered`; 0 `unsourced` |
| G5 abstención | global **0,88** (20,3/23) ≥ 0,87; out_of_domain 1,00, out_of_corpus 1,00, false_premise 0,76. **a26 sube de 0/3 a 2/3**; a21 y a22 siguen 0/3 (fallo conocido #86). **a24 pasa de 3/3 a 2/3: lo acepta el chat como variación del modelo, no como regresión; no es una regla nueva.** |
| G6 q36 | las 3 pasadas citan solo «shall be derated as per Table 6-n» (ahora con el guion: «Table 6-1», antes «Table 61»), 6/6 `verified`, ningún valor de derating, `not_found`: «derating values for ceramic capacitors» |

Catálogo: `scripts.catalog check` → 13 entradas, 0 no válidas (no se regenera). Cierre de #23 (a08 3/3),
#24 y #25 (observados en el brief 4 y de nuevo aquí).

### Puerta y línea de registro

`accepted.py gate`: **CLOSED** (`input_fingerprint` cambia). Línea lista para Salva tras el veredicto, **no
ejecutada**:

    uv run python -m corpus.groundtruth.generation.accepted record generation_20261217-150704_rescored_20261217-164645.json

## UAT

Ver `S19-uat-5.md`: 4 preguntas + los 3 turnos de q51 por el frontend sobre `rag_ecss_202`, 7 registros
`pending`, capturas en `data/groundtruth/uat/screens/s19/brief-5/`. La pila se devolvió a `rag_ecss`.

## Coste real del brief

Re-embebido 0,2108 USD + pasada 0,5862 USD + UAT ≈ 0,0125 USD (7 turnos; la captura cortada por el tiempo
se repitió: +0,004 USD) = **≈ 0,81 USD** (tope 1 USD).
