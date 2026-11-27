# Triaje de la auditoría post-máster (chat)

Entrada: `audit-report.md`. Cada hallazgo recibe una disposición y un destino en el roadmap
(`RAG-Guide/ROADMAP.md`, versión cerrada el 2026-11-27). F0 = Reorganización, F1 = Corpus completo,
F2 = Valor para ECSS, F3 = Presentación, F4 = Tras la respuesta. **Cerrar** = no se crea issue. **Vigilar** = issue con la etiqueta `watch`, sin milestone.

## Correcciones al handoff de S16

- **`main` ya está en `35158dc`**: S15 y S16 están en `main` y en `origin`. El punto «mergear en
  diciembre» no aplica.
- **El CI remoto no falla por minutos sino por facturación** («recent account payments have failed or
  your spending limit needs to be increased»). No se arregla solo al cambiar de mes: es una acción de
  Salva en GitHub → Billing. Hasta entonces, la puerta de CI no existe.

## S1

| ID | Disposición | Destino |
|---|---|---|
| E3-01 sin auth ni rate limit, tope global | **Arreglar antes de cualquier exposición:** token por invitado, rate limit y tope de coste por invitado además del global. | F3, primer brief |
| E1-11 soporte de la afirmación sin juez | Se mantiene la mitigación actual (aviso en About). El juez se construye cuando haya tráfico que muestrear; antes sería medir sobre 6 ejecuciones. | F4, gatillo: tráfico real |

## Eje 1 — Deuda

| IDs | Disposición | Destino |
|---|---|---|
| E1-X1, E1-X2, E1-X4, E1-X5, E1-20, E1-15a, E1-39, E1-43, E1-44 (push), E1-45 (Partial), E1-47, E1-48, E1-49 | Cerrar y corregir los docs | F0 |
| E1-X3 (a08, q10/q14, q26 fuera de las listas del repo) | Llevarlas a la lista de deuda del repo | F0 |
| E1-35: 26 UAT `pending` y las de S11/S12 sin registro | El chat las juzga o las marca `spurious` si ya no reproducen el sistema vigente | F0, tarea del chat |
| E1-38 / E3-13: base de dev en `0006` | `init` sobre la base de dev (migración hacia delante, no destructiva) | F0 |
| E1-07: Q-ST-80C con el 42 % de títulos | **Arreglo de producto visible**: es el estándar CORE. Entra con la generalización del parser. | F1 |
| E1-05: 42 chunks con «: » inicial · E1-25: 181 marcadores · E1-28 · E1-26 | F1 re-embebe el corpus completo de todos modos: entran ahí, en la misma pasada. | F1 |
| E1-24: grafo sin validar, que `app/` no usa | El informe de salud y el grafo visual dependen del extractor: validarlo es la primera tarea de F2. Unificar `corpus.graph` y `app/services/references.py`, o elegir uno. | F2, primero |
| E1-30 inyección · E1-01 moderación del feedback | Con acceso solo para ESA, el riesgo es bajo: vigilar. Si hay exposición más amplia, obligatorio. | F3 condicional (`watch`) |
| E1-02, E1-16, E1-19, E1-21, E1-37 (evaluación) | Ampliar los conjuntos al corpus completo | F1 |
| E1-10 (qué estándares faltan), E1-33 (wedge) | E1-10 queda resuelto con el corpus completo y las versiones (F1). E1-33: producto | E1-10 → F1 · E1-33 → F4 |
| E1-04, E1-06, E1-08, E1-09, E1-12, E1-13, E1-17, E1-18, E1-22, E1-23, E1-27, E1-29, E1-34, E1-40, E1-42, E1-46, E1-50 | Vigilar, sin cambios | — |
| E1-14 / E3-12: sesiones en memoria | **Una sola instancia para la demo.** El store compartido entra con la segunda réplica. | Vigilar, gatillo: 2.ª réplica |
| E1-31 / E3-16: `data/processed/` sin camino a otro entorno | Artefacto de release con su huella | F3 |
| E1-41: límites en las consolas | Acción de Salva | F0 |

## Eje 2 — Docs

Todo el eje 2a (E2-01 a E2-11) y la lista de 2b se corrigen en **F0 brief 1**.

**Reestructuración (2c): opción A**, con la sección de proceso reescrita sin el máster, no movida a
otro fichero (la D queda descartada). `CLAUDE.md` pasa a unas 200 líneas: reglas, mapa, comandos,
convenciones, tests, variables y la lista de deuda. El estado actual y **las cifras vivas pasan a un
único sitio**, `ARCHITECTURE.md` §0, y el resto de los docs las referencian en vez de copiarlas.
- B (generar las cifras con tooling): descartada por ahora. Gatillo: un nuevo desvío de cifras
  después de F0.
- C (partir `ARCHITECTURE.md`): aplazada. Gatillo: que CC necesite más de unos 30 k tokens de docs
  para una tarea típica después de F0.

## Eje 3 — Producción (todo F3, salvo lo indicado)

E3-01 a E3-04 (acceso, sesiones con TTL y tope, `max_length` y presupuesto en `/search`, ocultar
`/docs`, `/prompt` y `/search` fuera de dev) · E3-08 (actualizar `starlette` y `python-multipart`
primero; el resto, en lote) · E3-09 y E5-04 (sacar de la imagen de la API las dependencias de
adquisición del corpus) · E3-11 (purga programada de `request_log`, retención de `feedback` y borrado
por `session_id`) · E3-14 y E3-15 (backup y restore probado de `pgdata` y copia de `data/groundtruth`
y `data/processed`) · E3-19 y E3-20 (Art. 50: aviso permanente junto al cuadro de entrada, y las
respuestas del catálogo marcadas como precomputadas también en producción) · E3-05 (proxy headers,
si hay proxy).
E3-06, E3-07 (contraseñas de ejemplo) y el `LOG_LEVEL=DEBUG` de `.env.example` van en F0.
E3-17 y E3-18 son acción de Salva (facturación) más limpieza de ramas en F0.

## Eje 4 — Evaluación (F1 y F4)

- E4-14 (`LLM_FALLBACK_MODEL` fuera de la clave) → **F0**: una línea, y cierra un agujero real.
- E4-12 y E4-13 (el código de verificación y de retrieval no entra en la identidad): **no se mete el
  código en la clave**, porque cualquier cambio obligaría a re-evaluar. La puerta pasa a exigir el
  arnés cuando el diff toque una lista fija de módulos que deciden la salida. Se decide en F4.
- E4-15: la huella del gate se lee de `golden_set.json` y no de la base → se documenta como límite
  conocido; el arranque ya lo caza.
- E4-19 y E4-20: abstención con más de 20 casos, un conjunto multiturno propio y re-medir retrieval,
  todo sobre el corpus completo. Van a F1, porque la evaluación tiene que cubrir lo que se sirve.

## Eje 5 — Repo (F0)

E5-02: scripts de sesión → `scripts/archive/` · E5-03: `playwright` al grupo `dev` · E5-07: borrar
las ramas ya mergeadas (deshacerlo es trivial, pero borrar ramas es operación de git: se lo pide CC a
Salva en una línea) · E5-01, E5-05, E5-06, E5-08: sin acción.
