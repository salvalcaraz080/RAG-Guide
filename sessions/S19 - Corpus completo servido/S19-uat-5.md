# S19 · UAT del brief 5 — respuestas servidas sobre los 202

Pila Compose cambiada temporalmente a `rag_ecss_202` (`SERVED_DB`, `SERVED_PROCESSED_DIR`), huella
`b764629d9ae89e7d`, `output_key` `9448c8a6b0a3a863`; revertida a `rag_ecss` después (verificado: el API
vuelve a apuntar a `rag_ecss`). Cada pregunta, una vez, desde el frontend (Playwright); la respuesta servida
se leyó de `request_log`. Capturas: `data/groundtruth/uat/screens/s19/brief-5/` (no commiteadas).
Evidencia: `data/groundtruth/generation/runs/uat_s19_5_20261217.json`. Registros `pending` en
`corpus/groundtruth/uat/records.jsonl` (`S19-5-q1` … `S19-5-q5`, 7 filas).

| Caso | Pregunta | Estado | Lat. | Coste | Resumen |
|---|---|---|---|---|---|
| S19-5-q1 | revestimientos de radiadores, absortancia y emitancia | partial | 14,7 s | 0,00258 | cita los recubrimientos metálicos y la clasificación por αs/ε; no da valores típicos y lo declara |
| S19-5-q2 | derating de condensadores cerámicos | partial | 9,0 s | 0,00132 | solo «shall be derated as per Table 6-n», 6/6 `verified`; sin valores; declara que faltan los de cerámicos y la identificación de los códigos cerámicos |
| S19-5-q3 | margen de seguridad de una unión atornillada | answered | 13,8 s | 0,00185 | fórmula del MOS y guía del handbook por modo de fallo |
| S19-5-q4 | revisiones de ECSS-E-ST-40C y documentación | answered | 20,7 s | 0,00312 | SRR, PDR, CDR, QR, AR con los documentos por revisión |
| S19-5-q5 t1 | FMECA: categorías de severidad | answered | 15,7 s | 0,00253 | Tabla 4-1, cuatro categorías, citas literales |
| S19-5-q5 t2 | número de criticidad | answered | 19,6 s | 0,00316 | CN = SN × PN, tablas 5-2 y 5-3 |
| S19-5-q5 t3 | almacenaje y transporte (cambio de tema) | out_of_material | 4,1 s | 0,00110 | «no está en el material»; no arrastra FMECA como respuesta |

Para el chat (juicio): q2 repite el comportamiento del brief 4 (sin valores) pero ya con «Table 6-1»; q5 t3
se abstiene en lugar de contestar sobre almacenaje, lo que casa con una consulta cuyo material no está en
el corpus recuperado. Veredicto de los 7 registros: `pending`.

## Veredicto del chat (2026-12-17)

El render es correcto en las 7 capturas revisadas (fuentes, huellas de verificación, bloque de aspectos no
cubiertos, cambio de tema en la misma sesión). Se juzga el producto.

| Registro | Veredicto | Por qué |
|---|---|---|
| `S19-5-q1` | **partial** | Responde con lo recuperado (clasificación por αs/ε y rangos generales) y declara que faltan los valores típicos. Las cláusulas esenciales con los datos de pinturas blancas y OSR (E-HB-31-01 Part 6A §5.2.x) no llegan al contexto. Fallo de retrieval en un dominio nuevo |
| `S19-5-q2` | **partial** | No inventa ningún valor, cita 6/6 `verified` y ya con «Table 6-1». Pero no puede decir que 01-01/01-02 son los cerámicos (#87) ni dar los valores (#83). Honesto, pero no sirve todavía al ingeniero |
| `S19-5-q3` | **ok** | Fórmula del MOS de E-ST-32C con la interacción de modos de fallo, y guía del handbook por modo de fallo |
| `S19-5-q4` | **ok** | CORE sin regresión: SRR, PDR, CDR, QR, AR y los documentos por revisión, normativo frente a informativo bien distinguido |
| `S19-5-q5-t1` | **ok** | Tabla 4-1, cuatro categorías, citas literales |
| `S19-5-q5-t2` | **ok** | CN = SN × PN, tablas 5-2 y 5-3, umbral de criticidad |
| `S19-5-q5-t3` | **ko** | Rechazo falso: Q-ST-20-08C cubre almacenaje y transporte, pero la query arrastra FMECA y no llega nada del tema nuevo. Es exactamente #84 |
