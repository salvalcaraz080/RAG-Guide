# S20 — Versiones y fuente oficial · Consolidado

**Fase:** F1, puntos 4 (#16) y 5 (#17). **Cerrada el 2026-12-22.** Con S20, **F1 cumple sus tres
criterios de salida**: los 202 documentos en la base, la evaluación aceptada sin regresión en el CORE y
la actualización incremental probada con una revisión real.

## Estado final demostrable

1. **Revisión real por el camino incremental.** Q-ST-80C pasó de Rev.1 a Rev.2 con `corpus.update`, en
   una pasada. Solo se tocó ese documento (399 chunks insertados, 105 actualizados, 339 borrados y 29
   iguales) y no hubo ninguna petición de embedding. La base quedó igual a la servida, con tolerancia 0.
2. **Cada cita enlaza a la página de ecss.nl de su revisión**, con la fecha (los 202 enlaces responden
   200). La página del PDF aparece en las cláusulas con título (26.150) y las figuras se muestran bajo la
   cita (4.973 de 9.972).
3. **La portada vuelve a ofrecer ejemplos:** 10 en 4 áreas, aprobados a ciegas, con destacados de 4
   áreas distintas.

La huella (`b764629d9ae89e7d`) y la clave aceptada (`9448c8a6b0a3a863`) no se movieron en toda la
sesión. La puerta siguió `OPEN` y no hizo falta volver a aceptar la evaluación.

## Briefs

| Brief | Commit | Veredicto | Qué |
|---|---|---|---|
| 1 | `443c612` | ok | Revisión y estado en el manifiesto, historial de revisiones, caché de vectores por contenido, carga por presencia y `corpus.update` |
| 2 | `71d80bd` | partial | Metadatos en la servida, `revision_of` con corrigenda, paso A y medida D1–D4. Parado por G2: dos textos repetidos con vectores distintos |
| 2b | `6bc80be` | ok hasta la parada | Un texto, un vector; comprobación previa de fuentes. Parado por una guarda de retrieval mal escrita (mía) |
| 2c | `4f8a863` | ok | Paso B limpio, igual a la servida. Cierra #16 |
| 3 | `7f70f61` | ok | Enlace, página y figuras. G1 falló con las cláusulas sin título. Cierra #17 |
| 4 | `cea1cf6` | ok | Página solo con título; catálogo de 10 sobre los 202. Cierra #88 |
| 5 | `808aa29` | ok | Portada: texto honesto y destacados por área; veredictos transcritos |

**Coste real:** ~0,11 USD (embeddings de Rev.1 < 0,01; UAT del brief 3, 0,008; catálogo, ~0,10).
Previsto: < 0,25.

## Decisiones que quedan

- **Una revisión activa por documento canónico.** Las sustituidas van al historial, sin chunks.
  *Gatillo para reabrirlo:* un usuario con una revisión fijada por contrato (candidato a F4).
- **Caché de vectores por `sha256(embed_text)` + modelo + dimensiones, con la invariante «un texto, un
  vector».** La carga compara sin tolerancia.
- **`corpus.update` parsea los 202** (~54 min). *Gatillo para parsear solo los cambiados:* un cliente
  que actualice a menudo.
- **Qué evaluación exige una actualización:** D1 (consultas cuyo contexto cambia, coste 0) decide.
  Con ≤ 1/3, evaluación acotada; con más, completa. La revisión de un documento del CORE da completa y
  además anotación nueva: el 77 % de sus cláusulas juzgadas cambian de número.
- **Guarda de retrieval entre dos estados:** ninguna consulta cambia más allá de la variación entre
  corridas de un mismo estado (lo medido: 1 de 51 entre dos corridas iguales).
- **Página solo comprobada y solo con título.** Enlace a la página de la revisión, no al fichero. Todo
  fuera del prompt y del esquema de salida.

## Hallazgo principal

**La revisión a ciegas del catálogo rechaza 17 de 27 respuestas que la puerta automática aprobaba**
(estado, citas literales, `verified`). Se aceptaron 6 de 13 en software y 4 de 14 en los dominios
nuevos. Causas: atribución equivocada, el núcleo de la pregunta declarado como hueco, citas mal
ensambladas y conceptos mezclados. Las métricas aceptadas no lo ven. Es la medida más directa de #46 y
de la calidad real fuera del CORE: **la cobertura de 202 documentos está servida, pero la calidad
demostrada sigue concentrada en software.** Abierta en #97 (F2). Hasta entonces, la portada lo dice.

## Issues

- **Cerradas:** #16, #17, #88.
- **Abiertas:**
  - #91 (`watch`, el scraper no recoge los enlaces de las sustituidas);
  - #92 (F1, embeddings de consulta desde la caché);
  - #93 (`watch`, pies de figura con estilo de tabla);
  - #94 (`watch`, el índice de páginas descarta los requisitos numerados);
  - #95 (`watch`, 4.999 figuras de origen PDF sin imagen);
  - #96 (`watch`, PUA en 6.824 chunks de 64 documentos);
  - #97 (F2, la puerta aprueba lo que un revisor rechaza).

## Estado del roadmap

F1 cerrada. Lo siguiente es **F2 — Valor para ECSS como mantenedor**. Antes del informe de salud del
grafo, #97 pide una decisión: medir la calidad por respuesta fuera del CORE con un juez de soporte por
cita sobre el golden set v4, o aceptar que la página de calidad (F2.4) lo declare. Va al plan de S21,
junto con las debilidades heredadas de S19 (#83, #84, #86, #87).

## Pendiente de Salva

- **Limpieza irreversible, aprobada el 2026-12-22** (la ejecuta CC antes de la PR):
  - `data/processed.s18-26/`, `.s20-pre/`, `.s20-A/` y `.s20-pre-old/` (~1,9 GB);
  - `data/catalog/catalog.s20-pre.json` y `data/source_assets/clause_pages.s20-3.json`;
  - la base `rag_ecss_upd`;
  - la rama `s19-corpus-servido`.
  No bloquea la PR: nada de eso está en `main`.
- **Merge de la PR** de `s20-versiones-fuente`.

## Guide

Graduado en `RAG-GUIDE.md`:
- Phase 2.7: caché por contenido, carga por presencia, igualdad con la reconstrucción, con los números
  de Q-ST-80C;
- medición de retrieval: cómo se escribe una guarda con embeddings de consulta no deterministas;
- medición de retrieval: qué evaluación debe una actualización (D1, renumeración);
- catálogo: 17 de 27 rechazadas a ciegas;
- granularidad de cita: página comprobada y enlace a la página de la revisión.

## Feedback de Salva tras el cierre (2026-12-23)

- **«Indexed standards» sigue centrada en software:** sobra «Software relevance» y hay que aportar la
  metadata útil que ya tenemos. → issue nueva, F2.
- **Prefiltro por área de conocimiento en el chat**, cuando la calidad fuera de software mejore. Puede
  mejorar también el retrieval. → issue nueva, F2, `watch`, con gatillo en #97.
Borradores en `S20-issues-feedback.md`; las abre CC.
- **Aprobadas también:** redefinir CORE por área, detección semanal de publicaciones de ECSS y aviso cuando
  se pregunta por una revisión no vigente (F2); consultar revisiones sustituidas (F4, `watch`).
- **UAT de Salva en q33:** la tarjeta enseña la Table 4-3 partida en dos trozos sin nombre ni orden.
  Afecta a casi todos los chunks de tabla (5.148 de 5.184 no llevan su número). → issue nueva, F2. Los cinco
  borradores, en `S20-issues-feedback-2.md`.
