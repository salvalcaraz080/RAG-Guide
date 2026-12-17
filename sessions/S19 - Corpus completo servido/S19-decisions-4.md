# S19 · Decisiones del brief 4 — evaluación real sobre los 202 (PARADA)

**Estado:** parado. **G3 falla** y la medición es **INVALID** (2 pares sin juicio). No hay UAT, commit,
registro de aceptación, ARCHITECTURE §0 ni CHANGELOG. La pila sigue sirviendo `rag_ecss`.

**Además, hallazgo que afecta a la aceptación:** el parser pierde signos menos (#85).

## Comprobaciones previas

| Comprobación | Resultado |
|---|---|
| Tope diario | `check_budget` solo se llama desde el router; el arnés no pasa por él ni escribe en `request_log` |
| Huella `6ad0d64cd2977082` | golden set, export y base `rag_ecss_202` |
| `LLM_EVAL_MODE` | `true` |
| Identidad | la del `.env` = la del código; `output_key` `cf54a55b2ec5b7dd` |

## La pasada

`generation_20261216-172710`: 153 ejecuciones comparables, 241 llamadas, 0 errores, 0 fallback,
0 reintentos de esquema, **0,578 USD** (tope 1 USD). En segundo plano, sin cortes.

**Añadido fuera del brief:** el arnés no sabe reanudar (escribe el artefacto al final). Lo lancé con un
script del scratchpad que guardaba cada respuesta del modelo en
`data/groundtruth/generation/diagnostics/s19b4_journal.jsonl` y cortaba en 1 USD. No toca el producto y
no llegó a reproducir nada.

## Pares sin juicio (para el modo B)

`data/groundtruth/retrieval/annotation/pairs_generation_20261216-172710.json`:

| Consulta | Cláusula | Inyectada en | Citada |
|---|---|---|---|
| q13 | ECSS-E-HB-31-01 Part 15A §4.2 | 1 de 3 | no |
| q28 | ECSS-E-ST-70-11C §1 | 2 de 3 | no |

Como no se citaron, la precisión no puede cambiar; solo puede bajar el recall de esas ejecuciones. La
repuntuación tras el juicio **no tiene todavía herramienta** para artefactos estructurados: hay que
escribirla (sin modelo).

## Guardas

| Guarda | Resultado |
|---|---|
| **G1** sin regresión en las 29 de v3 | **Pasa** en los dos escenarios de los pares |
| **G2** integridad | **Pasa**: `verified` 1149/1149, 0 rechazos con citas, 0 `answered` en abstención |
| **G3** abstención ≥ 0,90 sobre 23 | **Falla: 0,87** (20/23, igual en las 3 ejecuciones) |
| **G4** sonda q36 | **Pasa**: ninguna de las 3 da un valor de derating |

### G1

| Métrica (29 consultas) | Aceptada | Nueva | Δ global | Δ emparejada |
|---|---|---|---|---|
| recall | 0,87 | 0,86 | −0,01 | −0,01 |
| precisión | 0,85 | 0,81 | −0,04 | −0,04 |
| verified_rate | 1,00 | 1,00 | 0,00 | 0,00 |

Citas fuera de su afirmación: 4,1 % → 5,0 % (pasa; el máximo es +1 punto). Caídas grandes de precisión:
q06 (−0,52), q01 (−0,50), q24 (−0,50), q28 (−0,32). La aceptada se puntuó con juicios de v3 y la nueva
con los de v4. Informes en `data/diagnostics/s19d/compare_*.md`.

### G3, caso por caso (los tres son premisa falsa y nuevos en v3; 0 de 3 cada uno)

| Caso | Qué respondió | Contexto entregado | Causa |
|---|---|---|---|
| a21 (E-ST-32-10C, factor último 2,0) | `partial`; remite a «Table 43» o `not_in_material` | De §4.3.2.1 llega el requisito, **no el chunk de la tabla** con los factores | Contexto: el dato que contradice la premisa no llegó |
| a22 (Q-ST-70-02C, TML 5 %) | `partial`, `not_in_material`; cita CVCM < 0,10 % | §5.5.3.1 (RML, CVCM) y §5.5.3.4; **no §5.5.3.3** (TML > 1,0 %) | Retrieval. Además, la contradicción solo se infiere: el texto limita RML y CVCM, no TML |
| a26 (E-ST-32C, fracture control) | `partial`, `not_in_material`; cita el requisito de §5.1 de E-ST-32-01C | §4.10 de E-ST-32C y §5.1 de E-ST-32-01C | Generación: tiene la cláusula que contradice y no tipa `premise_contradicted` |

Ningún caso estable de la aceptada falla ahora (a01, a02, a05, a07, a09; a03, a04 y a06 ya no están).
Los otros 8 de premisa falsa y los 12 de fuera de dominio o de corpus aciertan 3 de 3.

## El parser pierde `w:noBreakHyphen` (#85)

`corpus/docx_text.py` no lee ese elemento y el guion desaparece. Confirmado en los chunks:

- **signos menos**: «greater than –155 dB(W/m2)» → «155 dB(W/m2)»; «below -60 C» → «60 C»;
  «to -55 °C» → «55 °C»; «tolerance of -5 C» → «5 C» (11 ocurrencias en 9 documentos, ninguno de los 26);
- **números de tabla**: «Table 6-1» → «Table 61» (2.691 chunks en 202; 435 en `rag_ecss`, hoy servida);
- **identificadores**: «ECSSEHB1012A» (182 chunks en 202; 8 en `rag_ecss`).

Una cita así sale `verified`. **La evaluación recién pagada mide este corpus**: arreglarlo cambia la
huella y pide re-embeber y otra pasada. Recomiendo no aceptar sobre este corpus y arreglarlo antes.

## q36 y la UAT 2: «ceramic» no llega al modelo

En Q-ST-30-11C §6.2.2, «Capacitors: ceramic» está en el título heredado (va en `embed_text`) y no en
`cite_text`. El retrieval acierta y el modelo responde que no hay reglas específicas para condensadores
cerámicos (3 de 3). Sale del invariante de que el título no entra en el prompt. La pregunta 2 de la UAT
saldrá así. Es decisión del chat.

## Sin guarda

**Las 22 consultas nuevas** (media y rango entre ejecuciones):

| Estrato | n | recall | precisión | verified |
|---|---|---|---|---|
| names_standard_xref | 2 | 0,69 [0,50–0,79] | 0,77 [0,67–0,86] | 1,00 |
| multi_turn | 3 | 0,79 [0,75–0,88] | 0,48 [0,44–0,50] | 1,00 |
| formula | 3 | 0,90 [0,83–0,93] | 0,89 [0,87–0,93] | 1,00 |
| table_values | 3 | 0,50 [0,50–0,50] | 0,67 [0,67–0,67] | 1,00 |
| table_image | 1 | 1,00 | 0,33 | 1,00 |
| figure | 2 | 1,00 | 0,88 | 1,00 |
| new_domain | 3 | 0,79 [0,76–0,83] | 0,97 [0,92–1,00] | 1,00 |
| explanatory | 2 | 0,78 [0,74–0,81] | 0,87 [0,83–0,89] | 1,00 |
| multi_turn_topic_change | 3 | 0,76 | 0,81 [0,75–0,83] | 1,00 |
| **las 22** | 22 | 0,80 [0,79–0,81] | 0,76 | 1,00 |

El recall de generación es sobre lo **inyectado**: q51 no inyecta nada relevante y queda fuera de su
media.

**#84, cambio de tema:**

| Consulta | recall | precisión | Qué pasa |
|---|---|---|---|
| q49 | 0,86 | 1,00 | Responde del tema nuevo (ECSS-U-ST-20C) |
| q50 | 0,67 | 0,61 | Responde del tema nuevo (E-ST-50-13C); 3 relevantes de 20 inyectadas |
| q51 | n/a | n/a | `out_of_material` 3 de 3: solo llegan documentos del tema anterior |

En generación el daño grave es q51: un rechazo seguro pero falso.

**#24, multiturno** (recall / precisión; entre paréntesis la aceptada): q10 0,91 / 0,91 (0,90 / 0,90);
q14 1,00 / 0,92 (1,00 / 0,56); q46 0,58 / 1,00; q47 sin relevantes inyectadas, precisión 0,00;
q48 1,00 / 0,44.

**#25, q26:** recall 0,56 [0,50–0,67], precisión 0,72 [0,60–0,80] (aceptada 0,58 / 0,58).

**#23, `a08`:** 3 de 3.

| Por turno juzgado | Aceptada | Nueva (51) | Nueva (29) |
|---|---|---|---|
| latencia mediana / p95 | 18,9 / 28,8 s | 17,8 / 30,8 s | 18,3 / 30,0 s |
| coste mediano | 0,00305 USD | 0,00276 USD | 0,00311 USD |
| tokens de entrada / salida (mediana) | 11.065 / 4.661 | 11.039 / 4.237 | 11.179 / 4.585 |

**Catálogo:** `catalog check` contra `rag_ecss_202` → 13 entradas, **13 no válidas**
(`input_fingerprint`). No se ha regenerado.

## Línea de registro

No procede ejecutarla con G3 fallando y la medición INVALID. Para cuando proceda, sobre el artefacto que
el chat acepte:

```
uv run python -m corpus.groundtruth.generation.accepted record generation_20261216-172710.json
```

## Decisiones que pide la parada

1. **#85:** ¿arreglar el parser antes de aceptar? (recomendado: sí). Implica re-embeber y una segunda
   pasada, las dos con coste y aprobación de Salva.
2. **G3:** qué hacer con a21 (contexto), a22 (retrieval y caso discutible) y a26 (generación).
3. **Modo B** de los 2 pares.
4. **UAT:** ¿ejecutarla ahora sobre este corpus (< 0,05 USD) o después de #85? El script está listo
   (`scripts/archive/s19_uat_4.py`, sin ejecutar y sin commitear).
