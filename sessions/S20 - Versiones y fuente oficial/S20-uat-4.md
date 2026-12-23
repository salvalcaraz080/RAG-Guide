# S20 · UAT — Brief 4: portada con ejemplos del catálogo

Pila de Compose en producción, reconstruida con el catálogo nuevo (`/api/v1/examples`: 10 ejemplos, 4 áreas, 0
obsoletos). Las dos preguntas se hicieron desde el frontend con Playwright; ninguna llamó al modelo.
Evidencia: `data/groundtruth/generation/runs/uat_s20_4_20261222.json`; capturas en
`data/groundtruth/uat/screens/s20/brief-4/` (no commiteadas). Veredicto de q2 y q3: **`pending`** (records `S20-4-q2`, `S20-4-q3`).

| Caso | Qué | Resultado |
|---|---|---|
| **q1** portada | «Start from an example», a 1440 y 390 px (`q1_home_1440.png`, `q1_home_390.png`) | La portada ofrece 9 temas (Criticality, Verification & ISVV, Product assurance, Metrics & quality, Configuration & problems, Structural strength, Mechanisms, Materials & compatibility, Space environment) con los ejemplos del primero. axe contraste: 0 violaciones a 1440 y a 390 px |
| **q2** B vs C (`S20-4-q2`) | «What are the differences between software criticality category B and category C…?» | `served_from=catalog`, coste 0; 14 de 14 tarjetas con enlace a ecss.nl y fecha; «p. N» en las cláusulas con título (p. 74, 22, 101, 102…); las de Q-ST-80C sin título no llevan página; 0 nodos de desarrollo. axe: 0 / 0 (1440 / 390 px con ventana alta) |
| **q3** cargas en órbita (`S20-4-q3`) | «Why do spacecraft charge up in orbit…?» (q43) | `served_from=catalog`, coste 0; 9 de 9 tarjetas con enlace y página; **1 figura** cargada (1 de 1) bajo el verbatim. axe: 0 / 0 |

La elegí por tener figura: de las 10 respuestas del catálogo, solo la de q43 cita una cláusula con figura servible.

**Para el chat.** (1) La portada pinta los temas de los 9 como pestañas y los ejemplos del primero; el filtro por
**área** (`show_areas`) no aparece en la captura aunque ya hay 4 áreas: queda como pregunta de producto, no lo
he tocado. (2) La respuesta guardada de cada entrada es anterior a `sources`; el enlace, la página y las figuras
se añaden al servir, así que el catálogo no necesita regenerarse para llevarlos.
