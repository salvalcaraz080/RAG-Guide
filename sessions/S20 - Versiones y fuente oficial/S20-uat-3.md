# S20 · UAT — Brief 3: la tarjeta de fuente (enlace, figuras)

**Cómo se hizo.** Pila de Compose en modo producción (`docker-compose.yml`, `FRONTEND_ENV=production`,
`APP_ENV=production`, base `rag_ecss_202`, `output_key` `9448c8a6b0a3a863`, respuestas `live`). Cada pregunta se hizo **una
vez** desde el frontend con Playwright y la respuesta que se pintó se leyó de `request_log`
(`data/groundtruth/generation/runs/uat_s20_3_20261222.json`). **Coste: 0,00402 + 0,00254 + 0,00105 = 0,0076 USD.**
Como la primera captura no enseñaba bien el bloque de fuente (ver `S20-decisions-3.md`), las capturas son un **re-pintado
de las mismas respuestas guardadas**, con el frontend del árbol en producción y un proxy que devuelve la respuesta
almacenada y reenvía lo demás a la API real (las imágenes, de ella): sin segunda llamada al modelo. Capturas en
`data/groundtruth/uat/screens/s20/brief-3/` (no commiteadas). Veredicto: **`pending`** en `records.jsonl` (3 registros, S20-3-q1 a q3).

La **página del PDF no aparece en ningún caso**: la guarda G1 falló y no se muestra (`S20-decisions-3.md`). En el JSON
de la respuesta sí viaja (`sources[].page`).

## Casos

| Caso | Pregunta | Criterio de elección | Estado | Citas |
|---|---|---|---|---|
| **q1** | «How is the criticality category of a software item determined?» (literal) | La del brief | `answered`, 23,4 s | 9 cláusulas de 6 documentos (Q-ST-30C, Q-ST-80C, Q-ST-40C, E-HB-40A, Q-HB-80-03A) |
| **q2** | «What is the review driven lifecycle model in agile software development?» | **Cláusula con figura servible.** Salió de las 2.302 cláusulas con figura de imagen servible; la elegí por ser de un handbook CORE (E-HB-40-01A §6.6.2) y porque `/search` (sin generación) devolvía en primer lugar la 6.6.2.3, con su figura 6-4. | `answered`, 15,6 s | 3 cláusulas (6.6.2.2, 6.6.2.3, 6.6.2.4), cada una con su figura |
| **q3** | «How is the shear stiffness of a bonded rubber block calculated?» | **Documento de origen PDF.** E-HB-32-20 Part 6A es uno de los 31 documentos de origen PDF (sus figuras son `pdf_vector`); `/search` ponía en primer lugar la 75.3.8.2. | `answered`, 6,6 s | 1 cláusula (E-HB-32-20 Part 6A §75.3.8.2), con 1 figura sin imagen |

Ninguna lleva `needs_review`.

## Qué se comprobó en cada una (lectura del DOM de producción)

| | q1 | q2 | q3 |
|---|---|---|---|
| Tarjetas con línea de fuente / citadas | 9 / 9 | 3 / 3 | 1 / 1 |
| Enlaces a ecss.nl (`target=_blank`, `rel=noopener noreferrer`) | 9 | 3 | 1 |
| Fecha «published …» junto al enlace | sí | sí | sí |
| Miniaturas pintadas (cargadas) | 1 de 1 | 3 de 3 | 0 (no hay) |
| Nota «figure not shown — see the source» | 0 | 0 | 1 |
| Ampliar la figura (capa, Esc la cierra) | sí | sí | — |
| Nodos solo de desarrollo (`.added`, `.diag`, «In context, not cited») | 0 | 0 | 0 |
| Página «p. N» pintada | no | no | no |
| Hoja de la cita al pulsar `[n]` a 390 px | abre | abre | abre |
| axe, regla de contraste, 1440 px (medida / violaciones) | sí / 0 | sí / 0 | sí / 0 |
| axe, 390 px, hoja abierta (medida / violaciones)* | sí / 0 | sí / 0 | sí / 0 |

\* La regla se salta sola con la hoja abierta en una ventana de 900 px de alto (`getCellFromPoint`); medida otra vez con
la ventana alta (3.200 px), 69, 91 y 35 nodos comprobados.

## Los enlaces abren la página correcta

Los 7 documentos citados por las tres respuestas (`data/groundtruth/generation/runs/uat_s20_3_links.json`), una
petición cada uno con pausa: **200 y el número del documento en el título de la página, en los 7**: ECSS-Q-ST-30C Rev.1,
Q-ST-80C Rev.2, Q-ST-40C Rev.1, E-HB-40A, Q-HB-80-03A Rev.1, E-HB-40-01A, E-HB-32-20 Part 6A. (Y los 202 `source_url`
del corpus, en G3.) El endpoint de figuras, probado en la pila servida: figura servible → 200 `image/png`; figura de
origen PDF → 404 `figure not shown: pdf_vector`; id desconocido → 404 `figure not found`.

## Capturas (`data/groundtruth/uat/screens/s20/brief-3/`)

| Fichero | Qué es |
|---|---|
| `qN_card_1440.png` | Cabecera de la tarjeta y su línea de enlace con fecha, a 1440 px |
| `qN_figures_1440.png` | Las figuras bajo el verbatim (q2, q3), a 1440 px |
| `qN_page_1440.png`, `qN_page_390.png` | La página entera, a 1440 y a 390 px |
| `qN_card_390.png`, `qN_figures_390.png` | La hoja de la cita a 390 px: arriba (enlace) y abajo (figuras) |
| `q2_lightbox_1440.png` | La figura 6-4 ampliada |

## Lo que mira el chat

- q1: la tarjeta de Q-HB-80-03A §5.2.3.3 lleva la «Figure 5-4 — Software-level software criticality classification»
  (la clasificación de criticidad), una figura del handbook, no de la norma; las otras 8 cláusulas llevan el enlace sin figuras.
- q2: las tres tarjetas llevan su figura con pie («Figure 6-3: Model 1…», «Figure 6-4 Model 2…», «Figure 6-5…»).
- q3: la fórmula de la cláusula (la rigidez a cortante `Ks = GA/t`) está en el verbatim con un carácter que no se
  extrajo bien («GAK 󰀁 [75.3-11]»), defecto previo del corpus y ajeno a este brief; la figura 75.3-9 no tiene imagen (documento de origen PDF) y la tarjeta lo dice.
- Veredicto de cada caso: **pendiente**.
