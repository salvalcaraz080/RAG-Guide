# Informe — Auditoría post-máster (read-only)

**Árbol auditado:** `RAG-ECSS`, rama `main` @ `35158dc` (idéntico a `s16-llmops` y a `origin/main`), `git status` limpio al empezar y al acabar.
**Fecha:** 2026-11-27. **Coste:** cero llamadas LLM, cero embeddings nuevos.
**Qué se ejecutó:** `uv run pytest`, `ruff`, `accepted.py gate`, `scripts.catalog check`, `corpus.groundtruth.score`, `uv audit`, consultas de solo lectura a la base de desarrollo en marcha, `gh run list/view`, y una copia limpia de `HEAD` (sin `.env` ni `data/`) para reproducir el entorno de CI. Nada se editó en el repo; el único fichero creado es este.

**Convenciones.** Estado (solo Eje 1): `VIGENTE` · `RESUELTA` · `NO_APLICA` · `INDETERMINADA`. Tier 1 = con oráculo, Tier 2 = juicio. Severidad S1/S2/S3 según el brief. Un hallazgo sin evidencia no figura.

**Una limitación que condiciona todo el informe:** la base que corre en el stack local es la de **desarrollo** y está en la migración `0006`, sin `request_log` ni la vista de coste (hallazgo E3-13). No hay tráfico real desplegado, así que todo lo que dependa de datos de uso es `INDETERMINADA`.

---

## 1. Resumen ejecutivo

### Hallazgos S1

| ID | Hallazgo | Tier |
|---|---|---|
| **E3-01** | Sin autenticación, sin rate limiting y sin CORS; el único freno es un tope de coste **global** de 0,50 USD/día (≈ 178 respuestas a 0,0028 USD). Un llamador anónimo basta para agotarlo para todos los lectores (`503 budget_exhausted`). `/docs`, `/openapi.json`, `/redoc`, `/api/v1/prompt`, `/api/v1/search` y `/api/v1/sessions` responden sin credencial. | 1 |
| **E1-11** | La pertenencia y la literalidad de una cita no implican soporte de la afirmación. Medido en 6 ejecuciones («And for C?»): 2 atribuyen filas de otra categoría, una con cita literal `verified`. No hay juez de soporte. El aviso al lector existe (página About). | 1 |

### Recuento por eje y severidad (hallazgos con ID; las filas del Eje 1 llevan estado, no severidad)

| Eje | S1 | S2 | S3 | Tier 2 sin severidad |
|---|---|---|---|---|
| 1 · Deuda (E1-11 y contradicciones entre fuentes) | 1 (E1-11) | 2 (E1-X3, E1-X4) | 3 (E1-X1, X2, X5) | — |
| 2 · Documentación | 0 | 1 (E2-02) | 10 | 2c: sin severidad (propuesta de 5 opciones) |
| 3 · Producción | 1 (E3-01) | 13 | 7 | 2 (E3-19, E3-20, hechos de transparencia) |
| 4 · Evaluación | 0 | 5 | 3 | 1 (E4-19) |
| 5 · Repo | 0 | 0 | 7 | E5-01 (hechos) |

### Las tres cosas que más sorprenden frente a lo que dicen los docs

1. **El CI remoto no ha ejecutado nunca un job.** `CLAUDE.md` dice «remoto sin probar hasta diciembre» y «sin push hasta diciembre». Pero `main`, `s16-llmops` y `origin/main` ya están en `35158dc` y GitHub rechazó los tres jobs en 1–3 s: *«recent account payments have failed or your spending limit needs to be increased»* (`gh run view 46040087871`). Las tres últimas ejecuciones, incluidas las de `main`, son `failure` por facturación, no por código. En local, una copia limpia de `HEAD` con solo la clave falsa da **2162 passed, 1 skipped, ruff limpio, gate abierto**: el CI estaría en verde, pero hoy no hay una sola evidencia remota.
2. **El estado de ramas de los docs está obsoleto.** `CLAUDE.md` describe S16 como «rama `s16-llmops`, sin push» y S15 como «sin mergear». En el repo, 18 de 19 ramas locales (todas menos `s15-ci-redcheck`) ya están dentro de `main`, y `main` no tiene commits de merge (history lineal). El documento que CC lee primero le dice que el trabajo está en una rama aparte.
3. **Los números de evaluación citados no corresponden al artefacto vigente.** `CLAUDE.md` cita «1.057 juicios (667 relevantes)» para el golden set v3; `golden_set.json` tiene **1.203 (683)**: 146 juicios entraron el 2–5 nov. por importación de pares, *después* de la medición de retrieval que se cita (`measurement_20261101-192515`, p@k 0,48). La medición de generación aceptada (26 nov.) sí usa el set actual. Además, «204 chunks pasan de 512 tokens» da **382** (texto citable) o **779** (`token_count`) al contarlo en `chunks.json`, y solo 2 están marcados `oversized`.

Fuera del top tres, pero relevante para el roadmap: `uv audit` marca **117 avisos en 13 paquetes** del lockfile (E3-08), el tope de coste está **bien** en código, `.env.example` y docs de operación (0,50) salvo un comentario de `app/config.py` que aún dice 2 USD (E2-01), y la suite es sólida (2163 tests, 0 skips y 0 xfail en local).

---

## 2. Eje 1 — Deuda documentada: chequeo de realidad

Fuentes: **C** = `CLAUDE.md` § Decisiones pendientes / Estado; **A7** = `ARCHITECTURE.md` §7; **D** = `RAG-Guide/sessions/**/…decisions*.md`; **S16c** = cierre S16 (`S16-consolidado.md`, `S16-decisions-5/6`). «No reverificado» = el estado se toma del doc porque no hay oráculo barato; se marca `INDETERMINADA` solo si el brief lo exige, y aquí se prefiere `VIGENTE (doc)` cuando nada en el repo lo contradice.

### 2.1 Tabla

| Ref | Deuda | Fuentes | Estado | Evidencia |
|---|---|---|---|---|
| E1-01 | Moderación de los comentarios de feedback (toxicidad y datos personales) | C, A7, D S16-7 | VIGENTE | `grep -i "moderat\|input_guards" app/services/feedback.py app/routers/feedback.py` → 0 resultados. `feedback.comment` se guarda tal cual (`\d feedback`: columna `comment text`). |
| E1-02 | Golden set: nivel «esencial», consultas condicionales y revisión de juicios de q12/q14 | C, A7 | VIGENTE | Cada juicio solo lleva `relevant: bool` (claves de `judgments[0]`: `query_id, canonical_doc_id, section_number, relevant, evidence_quote, justification, note, model, date, protocol_version, source, review`). Estratos de `queries`: no hay `conditional` ni `essential` (13 estratos listados en E4-01). |
| E1-03 | Calidad del primer turno: 13/26 aprobadas, y sus ids (P1 plantillas DRD q01/q17/q18/q27; q05/q10/q29 huecos que niegan una NOTE; q13/q02 cita fuera de alcance; q19/q17 lead-in; q18 meta-afirmaciones; q02 `partial` sin hueco; q20/q24 retrieval servido como hueco; q12 `delegated` inyectado) | C, A7, D pre-M6b-4 | VIGENTE | `corpus/groundtruth/catalog/catalog.json`: 13 entradas; `uv run python -m scripts.catalog check` → «13 entries · 0 not valid». Los sub-ítems no se pueden reverificar sin pasada real: `INDETERMINADA` por ítem, `VIGENTE` en conjunto. |
| E1-04 | Verbatim sin saltos de línea (`cite_text` en una línea se pinta como párrafo) | C, A7 | VIGENTE | El arreglo declarado está en el parser y `corpus/parser.py:243` mantiene «literal list markers, known debt». No reverificado en render. |
| E1-05 | «: » al inicio de algunos verbatim | A7 (no en C) | VIGENTE | **42** chunks con `cite_text LIKE ': %'` (consulta a la base: `select count(*) from chunks where cite_text like ': %'` → 42; mismo recuento en `chunks.json`). A7 dice «algunos». |
| E1-06 | Primer bloque de respuesta tarda ~4 s tras arrancar el front | C, A7, D | INDETERMINADA | Hace falta cronometrar un front recién arrancado; no existe herramienta que lo haga. |
| E1-07 | Requisitos de Q-ST-80C sin título en la tarjeta | C, A7 | VIGENTE | Cobertura de `metadata.section_title` por documento en la base: `ECSS-Q-ST-80C` **0,42** (511 chunks); el siguiente peor documento es 0,98. Global 0,978. |
| E1-08 | Navegación a 390 px en tres filas | C, A7 | INDETERMINADA | Requiere captura Playwright (no se ejecutó; no hay oráculo en texto). |
| E1-09 | Selector de tema fuera del menú ⋮ | C, A7 | VIGENTE | Streamlit fijado en 1.67.0 (`uv.lock`); el doc afirma que esa versión no expone API. No reverificado contra versiones posteriores. |
| E1-10 | «Indexed standards» no compara con el catálogo ECSS (qué falta) | C, A7 | VIGENTE | `app/routers/standards.py` solo expone lo cargado; `data/inventory/` existe (156 K) pero ni `app/` ni `frontend/` lo leen como fuente de «faltantes» (el único `grep inventory` en el front es texto de `presentation.py`). |
| **E1-11** | **Soporte de la afirmación por su cláusula (sin juez por cita)** | C, A7, D S09-4, D S15-5 | VIGENTE | A7 §7: 6 ejecuciones, 2 con atribución a categoría equivocada, una con cita `verified`. Aviso al lector verificado: `frontend/presentation.py` («a verified quote does not prove that its clause supports the sentence»). **S1, Tier 1.** |
| E1-12 | Afirmaciones de ausencia normativa dentro del texto de una afirmación | C (implícito), A7, D S11 | VIGENTE | A7: 1 caso medido (`asserts_absence`, cota inferior), sin política. No reverificado. |
| E1-13 | Esfuerzo de razonamiento `medium` por defecto | C, A7 | VIGENTE | `grep -i "reasoning\|thinking" app` → solo un comentario de `embedding.py`; el código no fija nada, usa el defecto del proveedor. Decisión del chat: mantener. |
| E1-14 | Sesiones en memoria y un solo worker; sin persistencia, TTL ni federación | C (Variables), A7, D S05-1 | VIGENTE | `app/services/sessions.py:154` `self._sessions: dict`, sin TTL, sin tope, sin lock. `app/config.py:143` falla con `WEB_CONCURRENCY>1`; `uvicorn --workers N` no pasa por ahí (reconocido). Ver E3-02, E3-12. |
| E1-15a | Huecos tipados: `delegated` a un estándar indexado «sin implementar» | A7 (dice sin implementar) vs C (dice resuelto) | **RESUELTA** | `app/services/refinement.py:277-283` rellena `trace.delegated_to_indexed`; `app/schemas/query.py:207` define `Verification.delegated_to_indexed`. **Contradicción entre fuentes** (E1-X1). |
| E1-15b | Huecos tipados: el estado los trata como `not_found`, un rechazo los degrada | C, A7 | VIGENTE (por diseño) | `app/services/verification.py:336` TODO «whether a refusal may carry a verified typed gap». |
| E1-16 | Confirmar `bounded` con el estrato explicativo | C, A7 | VIGENTE | Los 13 estratos del golden set no incluyen ninguno explicativo ni de contenido de DRD como tal (`graph_drd` existe, 3 consultas; no es «explicativo»). `RETRIEVAL_EXPANSION=bounded` default (`.env.example`, `app/config.py`). |
| E1-17 | Expansión por referencia: encendida por excepción; latencia +30 %; punteros a documento (profundidad, selección) | C, A7, D pre-M6-4 | VIGENTE | Defaults `RETRIEVAL_XREF=clause_standard`, `RETRIEVAL_DOC_POINTER_MAX_DISTANCE=0.3758` (calibrada in-sample). Sin cambios desde pre-M6. |
| E1-18 | Nombres de DRD no adoptados (R = 1) | C, D pre-M6-5 | VIGENTE | `RETRIEVAL_NAMES` default `off` (`config.py`, `.env.example`). |
| E1-19 | Seguimientos conversacionales: límite en cambio de tema; reescritura con LLM diferida | C, A7, D S09 | VIGENTE | La query de retrieval concatena la pregunta y las últimas `RETRIEVAL_HISTORY_QUESTIONS=2`; no hay reescritura (`grep` sin resultados). Contaminación por cambio de tema: no medida. |
| E1-20 | Qué guarda el historial de un turno con tools | C, A7 | **NO_APLICA** | S12 decidió «sin LLM y sin bucle» (`S12-decisions.md:94,100`); `grep -rn "tool_calls\|role.*tool" app` → 0. La condición («depende de que S12 decida si hay bucle») está resuelta y los dos docs la siguen listando (**E1-X2**). |
| E1-21 | Routing con referencias (`names_standard_xref`) | C, A7 | VIGENTE | Última medición (`measurement_20261101-192515`): `names_standard_xref` en `defaults`, n = 2, p@k **0,21**, R@k 0,17. A7 cita 0,49 → 0,39 (de v2); la cifra de A7 no corresponde a la configuración vigente. |
| E1-22 | Reranker en producción: medido, no recomendado | C, A7, D S10-4 | VIGENTE (como decisión abierta) | `grep -rli "rerank\|sentence_transformers" app` → 0; solo existe el grupo `rerank` de uv y `corpus/groundtruth/retrieval/rerank*.py`. |
| E1-23 | 189 tablas pierden el alcance de su anotación al aplanar | C, A7 | VIGENTE (doc) | No reverificado: no se reejecutó `diagnose_tables`. |
| E1-24 | Grafo sin validar (etiquetado humano) | C (implícito), A7 | VIGENTE | `uv run python -m corpus.groundtruth.score` → «FAIL — precision 0.0% < 90%»; `precision_sample.csv`: 50 filas, **1** etiquetada; recall `recall_ECSS-Q-ST-80C_Rev.2.csv`: «no confirmed rows yet». Matiz: `app/` no importa `corpus.graph` ni `graph.graphml`; el camino de petición usa `app/services/references.py`, un extractor distinto cuyo etiquetado no mide este arnés (**INDETERMINADA** si equivalen). |
| E1-25 | Marcadores no citables siguen siendo chunks (181) | C, A7 | VIGENTE | `chunks.json` 13.876 − base 13.695 = **181**. |
| E1-26 | Ventana, solapamiento y contador de tokens; chunks sobre ventana sin marcar | C, A7, D S10-4 | VIGENTE, **cifra discrepante** | `count_tokens(cite_text) > 512`: **382** chunks (269 tablas, 97 secciones, 14 notas, 2 requisitos); `token_count > 512`: **779**; `oversized`: **2**. A7 dice «204». Ver E2-08. |
| E1-27 | 281 referencias de tablas fuera del grafo | C, A7 | VIGENTE | Suma de `table_references` en `data/processed/ECSS-*.json` = **281**; `references.json` = 329 entradas. |
| E1-28 | Identidad: ordinal posicional, 4 números de cláusula repetidos, autoridad en anexos informativos, marcadores de lista | C, A7 | VIGENTE | TODOs en `corpus/chunking.py:727`, `corpus/parser.py:222,243`. |
| E1-29 | Dos fuentes de «qué debería existir» (inventario vs manifiesto) | C, A7 | VIGENTE (doc) | No reverificado; `corpus/diagnostics/verify_parser.py:420` lleva un TODO relacionado (reconstruir doc_id desde el nombre de fichero). |
| E1-30 | Guardrail de prompt injection | A7 | VIGENTE | `app/services/input_guards.py:9` («It does NOT cover prompt injection») y `:114` TODO. |
| E1-31 | `data/processed/` fuera de git; `init` falla cerrado sin él | C, A7 | VIGENTE | `git ls-files \| grep ^data/` → 0; `docker-compose.yml:54` monta `./data/processed:ro`; `.dockerignore` excluye `data`. Sin release asset ni procedimiento. Ver E3-16. |
| E1-32 | `corpus/RUNBOOK.md` §12 no menciona el servicio `init` | A7 | VIGENTE | `grep -n "init" corpus/RUNBOOK.md` → solo los `init` de workspaces de verificación/absencia. |
| E1-33 | Schema definitivo, framework de agentes, trazabilidad de cita y wedge de producto | C, A7 | INDETERMINADA | Decisiones de producto; falta decisión del chat. |
| E1-34 | Backfill de UAT anteriores a S14 | C, D S14-3 | VIGENTE | D S14-3 recomienda no hacerlo. `records.jsonl` solo tiene sesiones S14, S15, S16, UX, pre-M6, pre-M6b (151 filas). |
| E1-35 | Veredictos de UAT en `pending` | D, `uat/records.jsonl` | VIGENTE | 151 filas: 122 `ok`, **26 `pending`**, 2 `ko`, 1 `partial`. Pendientes: `UX-7-*` (9), `M6b-2*` (13), `M6b-4-*` (4). Los 2 `ko` son un mismo caso duplicado (`S14-1-q14-a1`), `partial` es `S14-2-panel-look`. CLAUDE.md además lista «UAT pendientes de S12 (`S12-uat-5.md`) y S11 (`S11-uat-4.md`)», sin registros en el JSONL: **INDETERMINADA** su estado. |
| E1-36 | `a08` (premisa falsa tipada como `not_in_material`, 1 de 3) | S16c, D S16-5/6 | VIGENTE | `abstention_set.json` v2 contiene `a08`; `accepted.json` es la pasada donde falló. No aparece en C ni en A7 (**E1-X3**). Estable o no: `INDETERMINADA` (necesita otra pasada real). |
| E1-37 | Precisión de `multi_turn` (q10, q14) y de q26 en las próximas pasadas | S16c | VIGENTE (doc) | Solo en `S16-consolidado.md:96` y `S16-decisions-5`; ausente de C y A7 (**E1-X3**). El golden set tiene solo 2 consultas `multi_turn` (q10, q14, 3 turnos cada una). |
| E1-38 | Base de desarrollo sin migraciones `0007`/`0008` | D S16-2, S16-3 | VIGENTE | `select version_num from alembic_version` → `0006_feedback`; `\dt`: sin `request_log`. Consecuencia en dev: `cost_cap_unchecked` y cada `/query` deja `request_log_write_failed`. Ver E3-13. |
| E1-39 | El coste de los errores no llegaba a la fila de `request_log` | D S16-2 | RESUELTA | `app/services/request_log.py:118` `_attempts_cost`; CLAUDE.md lo documenta. |
| E1-40 | El 503 con la base parada no deja fila | D S16-2 | VIGENTE (por construcción) | Documentado como así. |
| E1-41 | Límites de gasto en las consolas de los proveedores | D S16-3, RUNBOOK §18 | INDETERMINADA | Acción de Salva, fuera del repo. |
| E1-42 | Cláusula inerte del guardrail de alcance (D3 de S16-4) | D S16-4 | VIGENTE | `grep -i scope app/services/input_guards.py` → 0: no hay guardrail de alcance como código; el alcance lo declara el modelo (`out_of_domain`). |
| E1-43 | Citas fuera de su afirmación: por tasa, no por «deben bajar» | D S16-5 | RESUELTA | CLAUDE.md: «`compare.py` juzga las citas fuera de su afirmación por tasa (+1 punto como máximo)». |
| E1-44 | CI remoto sin probar; push de briefs 2b–5 pendientes | C, D S15-2, S15-5 | **Push: RESUELTA. CI remoto: VIGENTE** | `git rev-list --left-right --count origin/s16-llmops...s16-llmops` → `0 0`; `origin/main` = `35158dc`. Pero `gh run list`: los últimos 4 CI son `failure` por facturación (E3-17). |
| E1-45 | Tooltip de «Partial answer» y frase de lo normativo | D S15-5, S16-1 | Partial: RESUELTA · `normative`: INDETERMINADA | El commit `5c4bb37` alinea el tooltip de Partial. El tooltip `normative` («binding text») quedó «decisión de texto para el chat» (D S16-1). |
| E1-46 | Ejemplos de UI sin fixture (❗, ↪️, avisos de corte, `[no source]`, `routing_filter_empty`) | D S15-5 | VIGENTE (doc) | No reverificado; costaría llamadas generarlos. |
| E1-47 | Rol de BD único y superusuario; Postgres en `0.0.0.0:5432` con contraseña por defecto | D S14-3 | **RESUELTA (con residuo)** | La API conecta como `rag_ecss_app` (`docker-compose.yml`), el puerto es `127.0.0.1:5432` (`docker-compose.yml:28`). Residuo: el propietario sigue siendo superusuario (lo usan `init`, Alembic y las herramientas del host) y `.env.example:93` propone `POSTGRES_PASSWORD=rag_ecss`. |
| E1-48 | Compartir `identity` (y otros módulos de `corpus/`) con la imagen de la API | D S10-2 (TODO «va con M6») | RESUELTA | `Dockerfile:53` copia `corpus/__init__.py, identity.py, log_config.py, manifest.py…`; `app/services/{bootstrap,ingestion,lexical_stats,table_labels}.py` importan de `corpus.*`. |
| E1-49 | Frases sin cita y ausencias en el cuerpo (diferido a S11); respuestas parciales con frase de rechazo (S11) | D S09-3/4 | Parciales: RESUELTA · Ausencias: ver E1-12 | `QueryResponse.status` incluye `partial`; `not_found` y `gaps` tipados existen. |
| E1-50 | Reabrir el reranker con otro modelo, GPU o reranker hospedado | A7 | NO_APLICA hoy | Condición de reapertura, no deuda activa. |

### 2.2 Contradicciones entre fuentes (Tier 1)

| ID | Contradicción | Sev. | Evidencia |
|---|---|---|---|
| E1-X1 | A7 dice que distinguir `delegated` indexado/no indexado está «sin implementar»; CLAUDE.md dice que se sirve ya como remisión dentro del corpus. El código da la razón a CLAUDE.md. | S3 | `ARCHITECTURE.md` §7 («Es determinista con el parser de `xref`, sin implementar») frente a `refinement.py:277-283`. |
| E1-X2 | CLAUDE.md y A7 mantienen abierta una deuda («historial con tools, depende de S12») que S12 ya cerró. | S3 | `S12-decisions.md:94,100` («sin LLM y sin bucle»); `grep tool_calls app` → 0. |
| E1-X3 | Debilidades de cierre de S16 (`a08`, precisión multi-turn q10/q14, q26) viven solo en `RAG-Guide/sessions`; ninguna está en C ni en A7, que son las dos listas de deuda del repo. | S2 | `grep -n "a08\|q26" .claude/CLAUDE.md ARCHITECTURE.md` → solo menciones de q26-g2 en otro contexto. |
| E1-X4 | CLAUDE.md afirma que S15/S16 están sin push/sin mergear; el repo las tiene pushed y mergeadas. | S2 | Ver E2-02. |
| E1-X5 | A7 cita `names_standard_xref` 0,49 → 0,39 / R@cand 0,14; la medición vigente da p@k 0,21 (n = 2). Mismo concepto, distinta configuración y golden set, sin nota. | S3 | `measurement_20261101-192515.md:26`. |

---

## 3. Eje 2 — Documentación

### 2a · Desvío (Tier 1)

**Tope diario de coste (caso pedido).** El valor vigente 0,50 USD figura en: `app/config.py:121` (`Field(default=0.5)`), `.env:42` y `.env.example:42` (`0.50`), `CLAUDE.md:213`, `ARCHITECTURE.md:1129` y `:3045`, `RUNBOOK.md:414`, `:423`. Sitios que **siguen diciendo 2**: solo uno vigente y otro histórico.

| ID | Hallazgo | Sev. | Evidencia |
|---|---|---|---|
| E2-01 | El comentario del campo dice «At ~0.003 USD an answer, **2 USD** is about 600 answers a day», justo encima del `0.5`. | S3 | `app/config.py:120-121`. El `CHANGELOG.md:144` también dice 2,00, pero es entrada histórica (y `:11` registra el cambio a 0,50): correcto. |
| E2-02 | `CLAUDE.md` describe el estado de ramas como lo que no es: «S16 … rama `s16-llmops` (… **sin push hasta diciembre**)» (`:279`), «S15 … cerrada en `s15-llmops`, **sin mergear**» (`:293`), «CI remoto sin probar hasta diciembre». | S2 | `git branch --merged main` incluye `s15-llmops` y `s16-llmops`; `git rev-list --left-right --count origin/s16-llmops...s16-llmops` → `0 0`; `origin/main` = `35158dc`. `git log --merges main` vacío. |
| E2-03 | Golden set v3: CLAUDE.md `:232` «1.057 juicios (667 relevantes)»; el fichero tiene 1.203 (683). | S3 | `python`: `len(judgments)=1203`, `relevant=True` 683 (origen: `annotation` 628, `pairs` 575). Los 1.057 son de `measurement_20261101-192515.md:3`; el fichero cambió en `a471e36` (5 nov.). |
| E2-04 | `ARCHITECTURE.md` §7 dice que `delegated` indexado está «sin implementar». | S3 | Ver E1-X1. |
| E2-05 | `README.md` está en «Estado actual (M2 — RAG)» y su ejemplo de respuesta ya no es el contrato: modelo `claude-haiku-4-5-20251001` (hoy `claude-haiku-5-5`), sin `status`, `statements`, `gaps`, `verification`, `degradations`. Su «Setup» pide solo `ANTHROPIC_API_KEY`; Compose exige además `POSTGRES_PASSWORD` y `APP_DB_PASSWORD` y la pregunta necesita `OPENAI_API_KEY` para embeber. | S3 | `README.md:7,36-47`; `docker-compose.yml:24` (`${POSTGRES_PASSWORD:?…}`); `QueryResponse` en `app/schemas/query.py:251-…`. |
| E2-06 | `COMMANDS.md` remite a un «Flujo de cierre de sesión» de CLAUDE.md que ya no existe (`grep "docker compose up --build" .claude/CLAUDE.md` → 0), describe el modelo de ramas como `sesion-NN` (el real es `sNN-nombre`) y se presenta como «proyecto del máster LIDR». No está en git (`git ls-files COMMANDS.md` → vacío; el propio fichero dice «excluido de Git»). | S3 | `COMMANDS.md:3,51,79,99-110`. |
| E2-07 | CLAUDE.md lista `ingestion` en «Orden del pipeline» del paquete `corpus/`; ese módulo no está en `corpus/` sino en `app/services/ingestion.py`. | S3 | `ls corpus/*.py` sin `ingestion.py`; `app/services/ingestion.py` existe. |
| E2-08 | La cifra «204 chunks pasan de 512 tokens estimados, casi todos tablas, y no marcados `oversized`» no reproduce: 382 por `count_tokens(cite_text)` o 779 por `token_count`, 2 con `oversized`. (La parte «casi todos tablas» sí: 269/382.) | S3 | Ver E1-26. |
| E2-09 | Nueve variables de presupuesto de tokens existen en `config.py` y `.env.example` pero no aparecen en la tabla de `ARCHITECTURE.md` §6: `RETRIEVAL_EXPANSION_{CLAUSE,TOTAL}_TOKENS`, `RETRIEVAL_XREF_{CLAUSE,TOTAL}_TOKENS`, `RETRIEVAL_DOC_POINTER_{MAX_POINTERS,MAX_CHUNKS_PER_POINTER,TOTAL_TOKENS}`, `RETRIEVAL_NAME_{MAX_CHUNKS_PER_NAME,TOTAL_TOKENS}`. | S3 | Script de contraste `config.py` ↔ `ARCHITECTURE.md` ↔ `.env.example` (anexo A-6). El resto de las 40 variables coincide entre `config.py` y `.env.example`. |
| E2-10 | Los comentarios de código citan «M1», «M2», «M6» (5 sitios en producción) y las pruebas citan «brief» (2); la regla de `CLAUDE.md` § Convenciones lo prohíbe («Ninguna cita a briefs, sesiones o auditorías en el código»). | S3 | `app/config.py:160` («deferred to M6»), `app/schemas/query.py:327-328`, `app/services/embedding.py:6`, `app/services/input_guards.py:114`, `corpus/diagnostics/inspect_graph.py:13`; `tests/app/test_llm_wrapper.py:81`, `tests/corpus/test_generation_harness.py:328`. |
| E2-11 | El nombre del proyecto de Compose y los `ids` de caso de UAT llevan sesión en el nombre por diseño (`S14-1-q14-a1`…), y un test de contrato depende de ellos (`tests/corpus/test_uat_records.py:131-148`), con un `skipif` por un artefacto de `data/` (`:151`). | S3 | Es la única dependencia de `data/` que salta en CI (E5-01). |

### 2b · Dependencia del máster (Tier 1; lista con ubicación, sin reescribir)

**`.claude/CLAUDE.md`** (7 menciones a «máster», 9 a `Mn`, 8 a `Snn`, 16 a «brief»):
- `:5` «Es proyecto de máster…»
- `:26` «**M2 (RAG) responde sobre el corpus**» como titular del Estado actual; `:167` «antes de M2».
- `:153`, `:157` referencias a `pre-M6-decisions-3.md` / `-5.md` como fuente de decisión.
- `:279-292` «**Sesión actual — S16 (LLMOps, M6)**» y los **7 briefs** numerados; `:293` «Sesión anterior — S15»; `:298` «UX (frontend, fuera del máster)»; `:304` «pre-M6»; `:308` «Resuelto en S10».
- `:316-317` «**Numeración:** aquí se numeran los módulos del *máster* (el pipeline RAG es M4)».
- `:321-347` § «Cómo se gestiona este proyecto» entera: Claude Chat / Claude Code, «ejecuta cada brief de principio a fin», la tabla de reglas (Alcance, Llamadas reales, Identidad de salida, UAT, Commits «uno por brief», Paradas, **Arranque** «CC busca en `C:\Users\salca\proyectos\RAG-Guide\sessions\` el brief más reciente»), el diagrama «Material nuevo del máster → …».
- `:432` convención de «no citar briefs», `:468` «cuenta como la pasada del brief», `:583` «depende de si S12 decide…», `:591` «Backfill anteriores a S14».
- `:604-626` «Checklist de fin de sesión» (commits «un commit por brief en la rama de la sesión»).

**`ARCHITECTURE.md`** (5 «máster», 30 `Mn`, 8 `Snn`): `:46`, `:54-56` (tabla «Evolución por módulos» M1/M2/M3+ con «🔲 pendiente»), `:58-59` nota de numeración, `:62-70`, `:154` («Flujo de una petición (M2)»), `:222`, `:571-573`; referencias a `SNN-decisions-*.md` en `:68`, `:299`, `:741`, `:947`, `:1070`; `:2628`, `:2877` («Empieza en S14»), `:2906` («máster + profundidad técnica antes que velocidad de prototipado»), `:3150`.

**`corpus/RUNBOOK.md`**: `:51` («commitea al cerrar cada brief»), `:313` («S07»), `:901`, `:933` (`accepted_by` con `chat: SNN brief N verdict`), `:936` («Un brief que cambie la identidad…»), `:959` (`--session S14`).

**`README.md`**: `:7` «Estado actual (M2 — RAG)». **`COMMANDS.md`**: `:3`, `:75`, `:79`, `:99-110`. **`RUNBOOK.md`** (operación): sin dependencia (0 menciones).

**Código y datos:** comentarios `M1/M2/M6` en los 5 sitios de E2-10; scripts con prefijo de sesión (`s15_uat_*`, `s16_uat_*`, `pre_m6b_uat_*`, `ux_uat_*`, `uat_s14_backfill.py`); `corpus/groundtruth/uat/records.jsonl` con campos `session` y `brief`; el gate (`accepted.py`) y el mensaje del `Settings` hablan de «el chat» como autoridad de aceptación (`accepted_by` = «chat: S16 brief 5 verdict»).

**CHANGELOG.md**: 11 «máster», 51 `Mn`, 168 `Snn`, 173 «brief» — es histórico por construcción y no cuenta como dependencia.

### 2c · Aptitud (Tier 2)

**Medidas.** `ARCHITECTURE.md` 3.220 líneas / 242 KB; `CHANGELOG.md` 4.205 / 265 KB (104 entradas); `corpus/RUNBOOK.md` 1.049 / 60 KB; `CLAUDE.md` 626 / 48 KB; `RUNBOOK.md` 497 / 25 KB; `COMMANDS.md` 176; `README.md` 59.

**Estado frente a historia.** Criterio usado: líneas que contienen marcadores de historia (`Snn`, `pre-M6`, «brief», «UAT», fechas ISO, «antes», «era», «se retiró», «decisions», «veredicto», «ejecución»), por sección. Es un **proxy** (un marcador no hace historia a una línea, y hay historia sin marcador), así que léase como cota:

| Documento / sección | Líneas | Con marcador | Lectura |
|---|---|---|---|
| CLAUDE.md · Estado actual | 297 | 28 (9 %) | Presente en forma densa. Los **~34 renglones de «Sesión actual / anterior / UX / pre-M6 / Resuelto en S10»** (`:279-312`) son narrativa de sesión pura (≈ 11 % de la sección); el resto es descripción del sistema con cifras de mediciones fechadas (`generation_20261126-143609`, `18,1 s`, etc.). |
| CLAUDE.md · Cómo se gestiona | 41 | 10 (24 %) | Proceso del máster; ver 2b. |
| CLAUDE.md · Decisiones pendientes | 74 | 7 (9 %) | Lista de deuda, no historia. |
| ARCHITECTURE.md §3 `app/` | 1.157 | 59 (5 %) | Descripción vigente. |
| ARCHITECTURE.md §5 `corpus/` | 1.343 | 68 (5 %) | Descripción vigente; **un solo sub-apartado** («Capa de datos vectorial», `:2038-2889`) ocupa **851 líneas / 60 KB** y contiene en realidad todo el diseño de retrieval, expansión, grafo y medición. |
| ARCHITECTURE.md §7 | 169 | 15 (8 %) | Deuda. |
| CHANGELOG.md | 4.205 | 100 % (historia) | 104 entradas; no contiene estado. |
| corpus/RUNBOOK.md | 1.049 | n. m. | Operación; mezcla procedimientos con «§14 cambiar algo que mueve la salida» y secciones de sesiones. |

Estimación gruesa: de las ~9.800 líneas de documentación, ~4.200 (43 %) son historia pura (CHANGELOG) y de las ~5.600 restantes **menos del 10 % es narrativa de sesión**; el problema de tamaño no es que el estado esté mezclado con historia sino que el estado en sí es muy largo y detallado.

**Duplicación (mismo hecho en ≥ 2 sitios).** `grep -c` por documento:

| Hecho | CLAUDE | ARCH | RUNBOOK | corpus/RUNBOOK | CHANGELOG |
|---|---|---|---|---|---|
| 13.876 chunks | 1 | 5 | 0 | 0 | 14 |
| 13.695 chunks en base | 1 | 7 | 1 | 1 | 4 |
| `ab3fce8b5cb1a0d4` (huella) | 1 | 0 | 0 | 1 | 8 |
| 166,5 s (timeout del front) | 1 | 3 | 1 | 0 | 1 |
| 13 de 26 aprobadas | 2 | 1 | 0 | 0 | 1 |
| `WEB_CONCURRENCY` | 1 | 2 | 0 | 0 | 2 |
| tope 0,50 USD | 1 | 2 | 2 | 0 | 1 |
| `text-embedding-3-small` | 2 | 2 | 0 | 2 | 0 |
| `claude-haiku-5-5` | 1 | 5 | 0 | 0 | 2 |

La regla de CLAUDE.md «una decisión vive en un solo sitio» se cumple para decisiones, pero **las cifras vivas se copian** en 3–5 sitios, y de ahí salen los desvíos de 2a (golden set, 204 chunks, 0,5/2 USD, ramas).

**Qué tiene que leer CC para arrancar una tarea típica.** `CLAUDE.md` entera siempre (47,7 KB ≈ 12 k tokens con ~4 car./token, ≈ 19 k con la regla de 2,5 car./token del proyecto); para una tarea sobre `/query`, `ARCHITECTURE.md` §3 (1.157 líneas, ~110 KB ≈ 28 k tokens) y, si toca retrieval, el apartado de 60 KB (~15 k). Es decir **40–60 k tokens de contexto antes de abrir un fichero de código** (estimación: tamaño en bytes / 4). La tabla «Dónde vive cada cosa» de CLAUDE.md es el único mapa corto.

**Propuesta de reestructuración (sin aplicar), con trade-offs.**

| Opción | Qué | A favor | En contra |
|---|---|---|---|
| A | `CLAUDE.md` pasa a ≈ 150 líneas: reglas, mapa, comandos y convenciones; el «Estado actual» sale a `ARCHITECTURE.md` o a un `STATE.md` | CC arranca con ~⅓ del contexto | Hay que decidir el hogar de las cifras vivas; riesgo de que el estado migrado se pudra sin dueño |
| B | Generar de un solo fichero de verdad las cifras vivas (huella, nº chunks, defaults, tope) y referenciarlas | Elimina la clase de desvíos de 2a | Requiere tooling nuevo (fuera de esta auditoría) y decidir qué es «cifra viva» |
| C | Partir `ARCHITECTURE.md` por capas (`app/`, `frontend/`, `corpus/`, retrieval) en un directorio y dejar un índice | Cada tarea lee ~1 fichero de 30–60 KB | Los enlaces internos (`§5`, «ver §3») usados en CLAUDE.md y código habría que reescribirlos |
| D | Sacar de `CLAUDE.md` § Cómo se gestiona / Checklist a un documento de proceso aparte, con el flujo ya sin máster | Separa «reglas de trabajo» del «sistema» | El flujo Chat/Code sigue siendo una dependencia; solo se mueve |
| E | No tocar y solo corregir los desvíos de 2a | Coste mínimo | El tamaño sigue creciendo ~100 líneas por sesión |

---

## 4. Eje 3 — Distancia a producción

Estado de cada punto: **qué hay / qué no hay / qué se asume**.

### Acceso

| ID | Hallazgo | Tier | Sev. | Evidencia |
|---|---|---|---|---|
| **E3-01** | **Qué hay:** ninguna autenticación, ninguna autorización, ningún rate limiting, ningún CORS. **Qué se asume:** que solo el front (loopback) llega a la API. **Efecto:** el freno de gasto es global (0,50 USD ≈ 178 respuestas a 0,0028 USD); un llamador anónimo lo agota para todos. | 1 | **S1** | `grep -rn -i "authorization\|HTTPBearer\|OAuth\|rate.limit\|slowapi\|limiter" app frontend` → solo comentarios sobre límites de proveedor. `app/main.py:50-57`: 6 routers + `RequestIDMiddleware`, sin más middleware. Preflight `OPTIONS /api/v1/query` con `Origin` ajeno → 405. |
| E3-02 | Sesiones: `POST /api/v1/sessions` sin autenticar crea una entrada en un `dict` sin tope ni TTL; cada sesión conserva hasta 10 turnos (`MAX_HISTORY_TURNS`) y las últimas 20 respuestas para feedback. Memoria sin cota ni expiración. | 1 | S2 | `app/services/sessions.py:154-170` (sin eviction), `:185-216`. |
| E3-03 | Límites de entrada: `question` 2–4.000 car. (`MAX_QUESTION_CHARS`, `app/schemas/query.py:25`), `comment` ≤ 2.000. **`POST /api/v1/search` solo tiene `min_length=3`**: sin máximo, y cada llamada embebe la consulta con la API de OpenAI. `/search` no pasa por el tope de coste (`check_budget` solo se invoca en `queries.py:86`). No hay límite de tamaño de cuerpo configurado en el servidor (`k` ≤ 50). | 1 | S2 | `app/schemas/search.py:10` (`min_length=3`, sin `max_length`); `app/routers/queries.py:86`. |
| E3-04 | Endpoints de documentación, depuración y operación expuestos sin condición de entorno: `/docs`, `/redoc`, `/openapi.json` (200), `/api/v1/prompt` (200: devuelve el system prompt completo), `/api/v1/search` (consulta cruda de retrieval), `/health*`. No hay endpoint de admin ni de ops (el informe y el purgado son scripts con credencial de propietario). | 1 | S2 | `curl` al stack local: `/docs 200`, `/openapi.json 200`, `/redoc 200`, `/api/v1/prompt 200`; `app/main.py:46-49` no fija `docs_url`. Nota: es el stack de **desarrollo**; el código no distingue por `APP_ENV`. |
| E3-05 | `uvicorn` sin `--proxy-headers`/`--forwarded-allow-ips` documentado: detrás de un proxy, el log de acceso mostraría la IP del proxy. | 2 | S3 | `Dockerfile:78` `CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]`. Hoy no hay proxy. |

### Secretos

| ID | Hallazgo | Tier | Sev. | Evidencia |
|---|---|---|---|---|
| E3-06 | **Bien:** las claves salen de `.env` (ignorado), se inyectan por `env_file` en Compose y no entran en la imagen; `.env` no está en git ni en ninguno de los 142 commits alcanzables; ningún patrón `sk-…` en ninguna revisión. En el log de la API (4.060 líneas, stack de desarrollo con `LOG_LEVEL` del `.env`): 0 coincidencias de `sk-ant|sk-proj|authorization|x-api-key|bearer`, 0 de `system.*prompt|<source id|"role": "user"`. `grep` de llamadas `logger.*` que incluyan `question/prompt/messages/comment` en `app/` → ninguna. **Pero:** `request_log` guarda `question` y el `QueryResponse` completo **a propósito**, y `feedback` guarda `question`, `payload` y `comment` (ver Datos personales). Y `.env.example:29` propone `LOG_LEVEL=DEBUG` (el default de código es `INFO`), con `LOG_LEVEL` copiado a producción. | 1 | S3 | `git ls-files \| grep -i env` → solo `.env.example`; `git rev-list --all \| xargs git grep -l -E "sk-(ant-)?…{30,}"` → vacío; `docker logs rag-ecss-api \| grep -c …` → 0 / 0. |
| E3-07 | Contraseñas por defecto en ejemplos: `POSTGRES_PASSWORD=rag_ecss` (`.env.example:93`), `APP_DB_PASSWORD=change_me_app_password` (`:99`), `DATABASE_URL` por defecto `rag_ecss:rag_ecss@localhost` (`app/config.py:73`). Compose exige que las variables existan, pero acepta cualquier valor. | 1 | S3 | `docker-compose.yml:24`, `.env.example:93,99,105`. |

### Cadena de suministro

| ID | Hallazgo | Tier | Sev. | Evidencia |
|---|---|---|---|---|
| E3-08 | `uv audit --frozen` (herramienta ya disponible, experimental) → **117 entradas de vulnerabilidad en 13 de 146 paquetes** del lockfile, exit 1. Cuenta GHSA y PYSEC por separado (muchos avisos son el mismo, p. ej. `urllib3` 6 = 3 + 3), y el lockfile incluye los grupos `dev`, `frontend` y `rerank`. Relevantes al **runtime de la API**: `starlette 1.0.0` (10; Host header, `request.form`, `StaticFiles`/UNC en Windows), `python-multipart 0.0.29` (8), `urllib3 2.7.0` (6), `certifi` (2), `anyio` (4), `dnspython` (2), `pydantic-settings` (1), `mako` (2, vía Alembic), `multidict` (2). Del front/rerank: `pillow 12.3.0` (62), `filelock` (9), `soupsieve` (8), `setuptools` (1). **Alcanzabilidad: INDETERMINADA** (no hay herramienta que cruce cada aviso con el código usado). | 1 | S2 | Anexo A-9. |
| E3-09 | Dependencias fijadas: `uv.lock` presente, `uv sync --frozen` en Dockerfiles y CI, `uv` 0.11.15 en Dockerfile, CI y `ci.yml`; LiteLLM acotado `>=1.106.0,<1.107` y con mapa de modelos empaquetado (`app/__init__.py`). **No fijadas por digest:** `python:3.11-slim` (ambos Dockerfiles) y `pgvector/pgvector:pg16` (`docker-compose.yml:19`) van por tag; `actions/checkout@v4`, `astral-sh/setup-uv@v6`, etc. por tag mayor. Contenedores API y front corren como `appuser` no-root (`Dockerfile:68`, `frontend/Dockerfile:43`); Postgres corre con el usuario por defecto de su imagen. La imagen de la API lleva dependencias de adquisición del corpus que `app/` no importa (`networkx`, `beautifulsoup4`, `lxml`, `pyyaml`, `python-docx`): `pyproject.toml` las declara como runtime y el Dockerfile usa `--no-dev`. | 1 | S3 | `grep -n "^FROM\|image:" Dockerfile frontend/Dockerfile docker-compose.yml`; conteo de imports por área (anexo A-8). |
| E3-10 | Modelos fijados: `claude-haiku-5-5` y `gpt-6-luna` (nombres sin fecha), aceptados por `PINNED_UNDATED_MODELS`; `model_not_pinned` al arrancar si no. La retirada de un snapshot cambia la huella (RUNBOOK §15). | 1 | S3 | `app/config.py` (`unpinned_models`), `app/main.py:14-16`. |

### Datos personales (hechos; la valoración RGPD es del chat)

| ID | Hallazgo | Tier | Sev. | Evidencia |
|---|---|---|---|---|
| E3-11a | **`request_log`** guarda por petición: `question` (texto íntegro del lector), `response` (el `QueryResponse` servido), `session_id`, `response_id`, `request_id`, desenlace, modelo, coste, latencia, etapas. **No** guarda IP, user-agent ni cabeceras. Retención: `REQUEST_LOG_RETENTION_DAYS=90` aplicada **solo a mano** (`scripts/request_log.py purge`); sin planificador. | 1 | S2 | `RequestLogRow` en `app/services/request_log.py:38` (campos de la fila); `scripts/request_log.py:4,25-48`; no hay cron ni job. |
| E3-11b | **`feedback`** guarda `session_id`, `question`, `payload` (la respuesta servida), `rating` y `comment` libre (≤ 2.000 car.), sin moderar y **sin retención ni purga alguna** (`grep purge\|retention scripts/feedback.py` → 0). | 1 | S2 | `\d feedback` en la base; `scripts/feedback.py`. |
| E3-11c | **Sesiones:** historial de turnos en memoria del proceso (preguntas del lector y respuestas); se pierde al reiniciar; sin TTL. | 1 | S3 | `app/services/sessions.py`. |
| E3-11d | **Borrado por usuario:** no existe identificador de usuario; el único vínculo entre filas del mismo lector es `session_id` (un UUID que genera el servidor y que mantiene el front en `st.session_state`). Sin endpoint ni script de borrado por `session_id`. La IP del lector no llega a la API (el front la oculta: la API ve la del contenedor del front). | 1 | S2 | `grep -rn "DELETE" scripts app` → solo `purge_statement`. |

### Supuestos de instancia única

| ID | Hallazgo | Tier | Sev. | Evidencia |
|---|---|---|---|---|
| E3-12 | Qué se rompe con dos réplicas: **(1)** sesiones y las últimas 20 respuestas para feedback (`session.responses`) viven en memoria de un proceso: con balanceo, un `session_id` es 404 en la otra réplica y el feedback de una respuesta servida por otra falla; **(2)** el tope diario lee `request_log_cost_today` (compartido, sí funciona con réplicas) pero es *lectura-luego-acción* sin bloqueo, así que N peticiones concurrentes pasan por debajo del tope a la vez (sobregasto acotado por concurrencia × ~0,003 USD); **(3)** `get_catalog()` carga el catálogo en un global de proceso (`catalog.py:263`; lectura, sin riesgo); **(4)** `lru_cache` de `Settings`/`context`/`embedding`, sin invalidación (no cambia en caliente). No hay `Lock` ni caché de respuestas (retirada). | 1 | S2 | `grep -n "asyncio.Lock\|Lock()" app` → 0; `app/services/sessions.py`; `app/services/cost_cap.py:84`. |
| E3-13 | La **base de desarrollo en marcha no tiene `0007`/`0008`**: sin `request_log` ni `request_log_cost_today`, `cost_cap_unchecked` deja pasar cada pregunta y cada `/query` registra `request_log_write_failed`. Es el problema que `S16-decisions-2/3` avisan a Salva (necesita `init`); lleva tres días sin resolverse. Con la base en este estado, el tope de coste **no protege** ese stack. | 1 | S2 | `select version_num from alembic_version` → `0006_feedback`; `\dt` sin `request_log`; `docker ps` → `rag-ecss-db Up 2 days`. |

### Persistencia y backup

| ID | Hallazgo | Tier | Sev. | Evidencia |
|---|---|---|---|---|
| E3-14 | **Qué vive solo en la base o en un volumen local:** `request_log`, `feedback` (irreproducibles) y la base entera en el volumen nombrado `pgdata`. El corpus de `documents/chunks/lexical_*/table_labels` es reconstruible desde `data/processed/` (`init`). **No hay backup ni restore documentado ni probado**: ni `pg_dump`, ni `backup`, ni `restore` en `RUNBOOK.md`, `ARCHITECTURE.md`, `corpus/RUNBOOK.md`, `README.md` ni `scripts/`. | 1 | **S2** | `grep -rn -i "pg_dump\|backup\|restore" RUNBOOK.md ARCHITECTURE.md corpus/RUNBOOK.md COMMANDS.md README.md .claude/CLAUDE.md scripts/*.py` → 0. `docker-compose.yml:114-117` (`pgdata`). |
| E3-15 | `data/` entera (raw, parse_ready, processed, groundtruth, ops, feedback, catalog) está fuera de git: **no hay copia en el repo** de `data/groundtruth/` (94 MB: ejecuciones del arnés, artefactos inmutables y sus digests), de `data/processed/` (115 MB) ni de `data/raw/` (41 MB, los DOCX fuente). La evaluación aceptada (`accepted.json`) guarda el `sha256` de un artefacto que solo existe en esa carpeta local. | 1 | S2 | `git ls-files \| grep ^data/` → 0; `du -sh data/*`; `accepted.json: artefact.sha256`. `uv run … accepted check` necesita ese fichero. |

### Artefactos de datos

| ID | Hallazgo | Tier | Sev. | Evidencia |
|---|---|---|---|---|
| E3-16 | `data/processed/` llega a un entorno nuevo **solo copiándolo a mano** (no hay release asset, ni descarga, ni script de obtención). Es reproducible desde `data/raw/` con el pipeline (`corpus/RUNBOOK.md`), pero eso exige los DOCX fuente, LibreOffice y re-embedding (coste de API). Tiene huella: `chunks.json.input_fingerprint = ab3fce8b5cb1a0d4` y `embeddings.json.chunks_fingerprint = ab3fce8b5cb1a0d4`; `init` es idempotente por esa huella y falla cerrado si falta la carpeta. | 1 | S2 | `data/processed/embeddings.json`: `corpus_version 2026-08-04.91bc8116`, `chunks_fingerprint`, `stage_fingerprint c54e2f865e3fb1a6`, 13.876 vectores `(13876, 1536) float32`. |

### CI

| ID | Hallazgo | Tier | Sev. | Evidencia |
|---|---|---|---|---|
| E3-17 | **El CI remoto no ha ejecutado nunca un job real**: todas las ejecuciones de `CI` listadas (`main`, `s16-llmops`, `s15-llmops`, `s15-ci-redcheck`) son `failure` en 1–4 s por facturación. Lo que **debería** correr (por `ci.yml`): `ruff check .`, `pytest -rs`, `accepted.py gate`, y en `push` a `main`/PR/`workflow_dispatch` `compose config` (prod y dev) y build de las dos imágenes sin push. Lo que **no** corre en ningún sitio: tests `real_llm` (8), `accepted.py check` (requiere el artefacto de `data/`), cualquier smoke contra stack, `uv audit`, escaneo de imágenes. Reproducción local en copia limpia: 2162 passed, 1 skipped, ruff y gate OK (anexo A-2). | 1 | S2 | `gh run list`, `gh run view 46040087871` («The job was not started because recent account payments have failed…»). |
| E3-18 | **Qué depende de las ramas**: `main`, `s16-llmops` y `origin/main` coinciden; `s15-llmops` está 5 commits por delante de su remota y `s09-fundamentos-RAG` 3, pero ambas están contenidas en `main`. `s15-ci-redcheck` es la única rama sin mergear (temporal, «no se mergea»). Ramas locales sin remota: `pre-m6-grafo`, `pre-m6b-calidad`, `s12-agentes`, `ux-frontend` (todas dentro de `main`). Tag: `pre-rebuild`. | 1 | S3 | `git branch --merged/--no-merged main`, `git rev-list --left-right --count`. |

### Transparencia hacia el usuario (Art. 50 del Reglamento de IA; solo hechos)

| ID | Hecho | Evidencia |
|---|---|---|
| E3-19 | **Qué ve el usuario que indica que habla con una IA:** el nombre del producto «**AI Assistant** for ECSS Standards» en la cabecera y la hero (`frontend/presentation.py:258`, `components/hero/hero.html:3`); el menú «About» con «Independent tool, not affiliated with ECSS or ESA» (`presentation.py:262-267`); la página About explica que «A language model writes the answer…». No hay un aviso permanente junto al cuadro de entrada de la página «Ask» más allá del nombre del producto (no se renderizó el front; texto leído del código). | `frontend/presentation.py`, `frontend/components/hero/hero.html`. |
| E3-20 | **Cómo se marcan las limitaciones:** insignias de estado (`Complete answer`, `Partial answer`, `Not found`, `Out of scope`, `Needs review`), marca `≈` en citas no literales, `[no source]`, avisos de `routing_filter_empty` y de recorte, y en la página About el límite explícito («verified quote does not prove that its clause supports the sentence»). **Respuestas del catálogo:** en producción la UI **no** dice que son precomputadas (misma espera y misma línea de estado que una en vivo; decisión registrada en CLAUDE.md); en dev sí («Precomputed»). Son respuestas generadas por el modelo y revisadas por el chat. | `frontend/streamlit_app.py:241-247,397,444`; `presentation.py:534`. Tier 2 la valoración. |

---

## 5. Eje 4 — Inventario de evaluación

### Conjuntos

| ID | Conjunto | Tamaño | Qué mide | Cómo se anotó | Último resultado (fecha, clave) | ¿Lo vigila una puerta? |
|---|---|---|---|---|---|---|
| E4-01 | **Golden set de retrieval v3** (`corpus/groundtruth/retrieval/golden_set.json`, protocolo 1.2, huella `ab3fce8b5cb1a0d4`) | 29 consultas en 13 estratos (`graph_drd` 3, `graph_by_name` 3, `graph_negative` 3, `names_standard` 2, `generic` 2, `paraphrase` 2, `comparative` 2, `cross_standard` 2, `multi_turn` 2, `names_standard_xref` 2, `graph_document_pointer` 2, `graph_applicability` 2, `graph_hierarchy` 2); **1.203 juicios** (683 relevantes; protocolos 1.0: 377, 1.1: 265, 1.2: 561); 0 con `review` pendiente | Relevancia binaria por cláusula con cita literal, p@k, R@k y recall por estrato | Sesión ciega fuera del repo con `protocol.md` (1.1/1.2) + importación de pares del «modo B» (575 juicios `pairs`, 628 `annotation`); consultas redactadas por `claude-opus-5-5` el 2026-10-12 | `measurement_20261101-192515`: `defaults` VALID, p@k **0,48**, R@k 0,34, con **1.057** juicios (anterior a 146 juicios añadidos en `a471e36`, 5 nov.) | **Parcialmente:** la huella del set entra en la identidad de salida (el gate la lee de `golden_set.json`), pero **nada reejecuta ni compara p@k de retrieval**. Una regresión de retrieval no activa ninguna puerta salvo que cambien los `RETRIEVAL_*`. |
| E4-02 | **Abstención v2** (`generation/abstention_set.json`, versión 2) | 9 casos: `out_of_corpus` 4, `false_premise` 3, `out_of_domain` 2 | Regla de acierto mecánica sobre la respuesta servida (`answered` nunca acierta) | Sesión ciega de verificación de ausencia (`absence.py`, protocolo `ABSENCE.md` 1.0); 7 de 9 con `verification` registrada (`a03`–`a09`), `a01`–`a02` (`out_of_domain`) con `unverified_reason` | `generation_20261126-143609`, `defaults`, 3 ejecuciones: abstención correcta **0,96**, 0 `answered`; `a08` falló 1 de 3 | **Sí, en `compare.py`** como guarda bloqueante (ningún `answered`, ningún caso estable 3/3 en la referencia falla); **no** en CI (CI no corre el arnés ni `compare`). |
| E4-03 | **Generación sobre el golden set v3** (arnés `generation/`) | 29 consultas × 3 ejecuciones | Recall de cita condicionado, precisión, tasa `verified`, `status`, tokens, caché, recortes, coste, latencia | Mecánica (verificación contra cláusulas); no juez LLM por cita | **Evaluación aceptada** `accepted.json`: `output_key cc22cc5ed0afcc6c`, `generation_20261126-143609`, recall **0,87**, precisión **0,85**, `verified` **1,00**, mediana **18,9 s**; aceptada por «chat: S16 brief 5 verdict, 2026-11-26» (`recorded_on 2026-11-26`) | **Sí:** `accepted.py gate` (ver E4-05). |
| E4-04 | **Catálogo de ejemplos** (`catalog/catalog.json`) | 13 entradas aprobadas (de 26 consultas), 8 temas | Que una respuesta revisada sigue siendo válida con la clave del sistema | Subagente independiente + juicio del chat | `scripts.catalog check`: «key cc22cc5ed0afcc6c · 13 entries · 0 not valid» | **Parcialmente:** la clave de validez invalida la entrada si cambia la identidad; **no** recompone con la composición vigente (existe `recompose`, manual). |
| E4-05 | **Multiturno** | No hay conjunto propio: son las 2 consultas `multi_turn` del golden set (q10, q14, 3 turnos cada una) | Retrieval y generación del último turno | Las del golden set | q10/q14: precisión −0,07/−0,22 entre pasadas (S16-decisions-5) | No: sin umbral propio; el estrato `multi_turn` es de n = 2 ("un estrato aislado no decide": ruido hasta ±0,47). |
| E4-06 | **Grafo de referencias**: `graph_targets.json` (40 aspectos por `edge_kind`) + `graph_reach` + `graph_guards` + `graph_report` | 40 aspectos / 15 consultas `graph_*` | Si la respuesta llega al contexto; guardas de adopción v2 | Aspectos etiquetados con el golden set | `reach_20261105-160203` | No (instrumento de decisión de la sesión pre-M6, no puerta). |
| E4-07 | **Verificación independiente** de `not_found` (`verification/cases.json`, protocolo 1.2) | `data/groundtruth/verification/cases.json` + `checks/` | Si un `not_found` se contradice con el corpus (B1–B4/A/C) | Sesión ciega con `new → fase 1 → reveal → fase 2 → check` | No cuantificado en este informe | No. |
| E4-08 | **UAT** (`uat/records.jsonl`) | 151 registros (S14 20, S15 17, S16 33, UX 61, pre-M6 3, pre-M6b 17) | Casos de aceptación con la respuesta guardada | CC ejecuta, el chat juzga | 122 `ok`, 26 `pending`, 2 `ko` (un caso duplicado), 1 `partial` | No. |
| E4-09 | **Ground truth del grafo** (`precision_sample.csv`, `recall_*.csv`) | 50 filas de precisión (1 etiquetada); recall: 58 filas, 0 confirmadas | Precisión y recall del extractor de referencias | Humano (sin hacer) | `corpus.groundtruth.score` → **FAIL** | No (el «gate» del score no está en CI). |
| E4-10 | **Suite de contrato** | 2.171 tests recogidos (2.163 + 8 `real_llm` deseleccionados) | Contrato del código, determinista, mockeado | — | 2.163 passed (local, 186 s) / 2.162 + 1 skipped (copia limpia, 209 s) | **Sí, en CI**, pero el CI remoto no corre (E3-17). |
| E4-11 | Tests `real_llm` | 8 (`test_input_guards.py` ×2, `test_system_prompt_provider_agnostic.py` ×6) | Moderación real y citación real con los dos proveedores | — | Sin ejecución en este informe (cuestan llamadas) | No (excluidos por `addopts`). |

### La puerta `accepted.py gate`: qué cubre y qué no (Tier 1 sobre código)

**Qué hace** (`corpus/groundtruth/generation/accepted.py:225-268`, paso del job `test` de CI): sin base, red ni `.env`, reconstruye desde el código la identidad que un cambio enviaría y la compara componente a componente con `accepted.json`; falla si algún componente difiere, si `output_key` no es el digest de la identidad registrada, o si `accepted_by` está vacío. Hoy: `OPEN`, exit 0.

**Qué entra en la identidad** (`app/services/catalog.py:35-52`): huella del corpus (**leída de `golden_set.json`**, no de `data/`), modelo de embeddings por defecto, digest del prompt + esquema, y los **valores por defecto** de `LLM_MODEL`, `MAX_INPUT_TOKENS`, `MAX_OUTPUT_TOKENS`, `GENERATION_GAP_KINDS` y todo `RETRIEVAL_*` salvo `RETRIEVAL_HISTORY_QUESTIONS`.

| ID | Qué cambio pasaría sin activar la puerta | Tier | Sev. | Evidencia |
|---|---|---|---|---|
| E4-12 | **Código que decide qué cita se muestra**: `verification.py`, `refinement.py`, `composition.py`, `statements.py`, `citations.py`. La identidad no incluye su código; el propio CLAUDE.md lo reconoce para la composición («la clave no cubre la composición»). Las respuestas guardadas del catálogo y las del arnés dejarían de corresponder a lo que se serviría hoy sin que nada lo avise. | 1 | S2 | `catalog.py:35-41` (lista de ajustes); `accepted.py:225-243`. Existe `scripts/catalog recompose` pero es manual. |
| E4-13 | **Código de retrieval** (`retrieval.py`, `accumulator.py`, `expansion.py`, `doc_pointers.py`, `references.py`, `routing.py`, `context.py`) con los mismos defaults. | 1 | S2 | Solo los defaults entran en la clave. |
| E4-14 | **`LLM_FALLBACK_MODEL`** (no está en `_KEY_SETTINGS`), `LLM_ATTEMPT_TIMEOUT_SECONDS`, `REQUEST_DEADLINE_SECONDS`, `MAX_HISTORY_TURNS`, `RETRIEVAL_HISTORY_QUESTIONS`. El **fallback** es el modelo que responde cuando falla el primario; su salida no está evaluada y es un `gpt-6-luna` distinto del que se aceptó. | 1 | S2 | `catalog.py:39`. En el log de ops, `fallback_used` es solo un aviso. |
| E4-15 | **Re-chunking o re-embedding del corpus** sin tocar `golden_set.json`: la huella que el gate compara sale del golden set, no de `data/processed/`; en CI no hay `data/`. Un corpus nuevo solo se detecta si alguien actualiza la huella del golden set. | 1 | S2 | `accepted.py:225-243` (`golden["input_fingerprint"]`). El arranque real sí lee la huella de la base (`output_identity_not_accepted`). |
| E4-16 | **Versiones de dependencias** (`uv.lock`: LiteLLM, SDK de OpenAI, Streamlit, Pydantic), el **snapshot** que el proveedor sirve tras el alias (RUNBOOK §15), y los **parámetros de proveedor no fijados** (razonamiento `medium` por defecto del proveedor, temperatura). | 1 | S3 | `app/__init__.py` fija solo el mapa de modelos de LiteLLM. |
| E4-17 | **La interfaz**: `frontend/` no está en la identidad ni cubierta por ninguna evaluación; el contrato lo cubren tests con fixtures, y el render, UAT humana. | 1 | S3 | `tests/frontend/`. |
| E4-18 | El gate **no corre en CI remoto** hoy (E3-17); en local, `accepted.py check` necesita `data/groundtruth/generation/runs/generation_20261126-143609.json`, que no está en git (E3-15). | 1 | S2 | `accepted.py:197-222`. |

### Lo que no se mide (Tier 2)

¿Hay datos en `request_log` que lo permitirían? **Hoy no hay tráfico real**: la base de desarrollo no tiene la tabla (E3-13), y los informes `data/ops/ops_report_20261127T*.md` salen de pilas desechables de UAT (3 peticiones; «today 0.0000 / 2.00 USD», anterior al cambio del tope). Con tráfico real, `request_log` guardaría `question`, `response`, `status`, huecos, degradaciones, `model_used`, `fallback_used`, intentos, recuentos de cita antes de reparar, coste, latencia y etapas.

| Dimensión sin instrumento | Qué existe hoy | ¿Mediría `request_log`? |
|---|---|---|
| Citas **entre estándares** (respuesta que depende de lo que otro estándar remite) | Estratos `cross_standard` (2) y `graph_*` (15 consultas, 40 aspectos) en el golden set; sin métrica en producción | Parcialmente: la fila lleva `retrieved_context` con `origin`/`edge_kind`, de modo que se podría contar cuántas respuestas sirven material traído por `xref`/puntero y cuántas lo citan; no si fue correcto |
| **Tablas** (las 189 que pierden alcance de anotación; la tabla D-1 de Q-ST-80C) | Un caso de verificación y una medida puntual de «And for C?» | No directamente; sí `chunk_type`/`anchor` de lo citado |
| **Latencia de extremo a extremo** con el navegador | `latency_ms` y `query_stages` del servidor; el cliente nunca se mide (incluye el «primer bloque 4 s») | Servidor sí; cliente no |
| **Consultas fuera del corpus CORE** (ADJACENT: M-ST-10C, M-ST-40C) | Abstención v2: 9 casos (2 `out_of_domain`) | `declared_status`/`status` y estándar de lo citado permitirían ver deriva |
| **Idioma de la pregunta** | El producto es inglés (`question` libre); sin pruebas de otro idioma | Se podría detectar a posteriori en el texto de `question`; no hay clasificador |
| **Robustez a reformulación** | Estrato `paraphrase` (n = 2) y `names_standard` | No: exige pares de preguntas equivalentes |
| **Prompt injection** | Sin guardrail (E1-30) ni casos en el conjunto de abstención | Solo si hay petición hostil registrada |
| **Seguimientos y cambio de tema** | `multi_turn` n = 2 | `session_id` permite reconstruir sesiones |
| **Calidad percibida** | `feedback` («Poor / Could be better / Perfect») | Sí, con N suficiente |
| **Soporte de la afirmación** (E1-11) | Sin juez; una medición puntual | No |

| ID | Hallazgo | Tier | Sev. | Evidencia |
|---|---|---|---|---|
| E4-19 | Un set de abstención de 9 casos (de los cuales `a08` es inestable) y 2 consultas `multi_turn` son los dos conjuntos más pequeños de los dos riesgos que más duelen (responder de más; perder contexto), y ninguno tiene su propia métrica en una puerta. | 2 | — | Ver E4-02, E4-05. |
| E4-20 | La medición de retrieval de referencia (p@k 0,48) sigue citada como vigente aunque el golden set cambió después; **para reverificar hace falta reejecutar el arnés de retrieval** (embebe consultas con la API de OpenAI, es decir llamadas nuevas): `INDETERMINADA` en esta auditoría. | 1 | S3 | `measurement_20261101-192515.md:3` frente a `golden_set.json`. |

---

## 6. Eje 5 — Salud del repo (solo Tier 1)

| ID | Hallazgo | Sev. | Evidencia |
|---|---|---|---|
| E5-01 | **Tests:** 2.171 recogidos; 2.163 pasan y 8 `real_llm` se deseleccionan por `addopts`. **0 skips, 0 `xfail`** en local; en copia limpia (sin `.env` ni `data/`) 1 skip: `tests/corpus/test_uat_records.py:151` (`skipif` por un artefacto de `data/`). Suite: 186 s (local) / 209 s (copia limpia, 20 s de `uv sync` aparte); `ruff check .` → «All checks passed!». Intermitencia: no observada en las 2 ejecuciones completas (sin repetición dirigida; **no** se puede afirmar estabilidad). 126 ficheros de test; 9 usos de `sleep/random/time.time/datetime.now` en tests, no auditados uno a uno. | — | Anexo A-1, A-2. |
| E5-02 | **Scripts de investigación puntual commiteados.** De 43 ficheros en `scripts/`, 26 son de una sesión concreta o salida de una ejecución: `s15_uat_{1,3,4,5}.py`, `s16_uat_{1..7}.py`, `pre_m6b_uat_{2,2b,4}.py`, `uat_s14_backfill.py`, `ux_uat_{5,6,7}.py`, y 7 `output_*.txt` (`output_clause_coverage`, `_examples`, `_gap_kinds_precheck`, `_latency_baseline`, `_lexical_checks`, `_standard_precheck`, `_ttft_baseline`). CLAUDE.md dice que estos «no se mantienen». Los CLIs de operación son 7 (`smoke`, `catalog`, `feedback`, `request_log`, `ops_report`, `notfound_diagnosis`, `context_digest`). | S3 | `ls scripts`, `git ls-files scripts`. |
| E5-03 | **Dependencia sin declarar:** 7 scripts importan `playwright` (`ux_captures.py` y otros) y `pyproject.toml`/`uv.lock` no la contienen (0 coincidencias en ambos). Esos scripts no se pueden ejecutar desde un clon limpio. | S3 | `grep -c playwright pyproject.toml uv.lock` → 0/0; `grep -rl "import playwright\|from playwright" scripts` → 7. |
| E5-04 | **Dependencias de runtime no usadas por `app/`:** `networkx`, `beautifulsoup4`, `lxml` (solo en tests), `pyyaml`, `python-docx` y `requests` (en `app/`: 0 imports; solo `corpus/`, `scripts/`, `frontend/`) están en `[project].dependencies` y se instalan en la imagen de la API. `openai` sí se importa (`context.py:14`, `embedding.py:101`, `input_guards.py:13`) aunque CLAUDE.md dice que se habla con los proveedores «por HTTP»: es el SDK para embeddings y moderación (el de `anthropic` no está, como se dice). | S3 | Recuento de imports por área (anexo A-8). |
| E5-05 | **Código muerto en `app/`:** ninguna función ni clase pública sin referencias (único candidato, `search_chunks`, es un handler de FastAPI). `TODO`s: 9 `# TODO: pending decision in Claude Chat` y 1 `TODO` de guardrail en `app/` y `corpus/` (listados en E1-28/30). `print(` en producción (`app/`, `frontend/`): 0 (las 4 coincidencias del `grep` eran `fingerprint(`); `corpus/` imprime en 225 sitios (salida de CLI offline). | S3 | Anexo A-7. |
| E5-06 | **`__pycache__` y cachés:** existen en la raíz y por paquete, pero están en `.gitignore` y `git ls-files \| grep -c __pycache__` → **0**; `.env`, `.pytest_cache`, `.ruff_cache`, `data/` también ignorados. `git ls-files` tiene 368 ficheros; ningún CSV/DOCX/NPY/PKL/parquet versionado. | S3 | `git check-ignore -v`. |
| E5-07 | **Git:** 19 ramas locales; solo `s15-ci-redcheck` no está mergeada. Commits «sin push» respecto de sus remotas: `s09-fundamentos-RAG` (3), `s15-llmops` (5), ambos ya dentro de `main`/`origin/main`. Ramas sin remota: `pre-m6-grafo`, `pre-m6b-calidad`, `s12-agentes`, `ux-frontend`. `git status` → limpio (sin ficheros sin seguimiento) antes y después de la auditoría. | S3 | Anexo A-3. |
| E5-08 | **Higiene del repo respecto del propio flujo:** `RAG-ECSS.code-workspace` está versionado; `COMMANDS.md` no (declarado «de uso personal»). 142 commits en total; la historia de `main` es lineal (0 merges). | S3 | `git ls-files`, `git log --merges main`. |

---

## 7. Anexo — Comandos y salidas (reproducibles)

Todos desde `c:\Users\salca\proyectos\RAG-ECSS` salvo indicación.

**A-1 Suite local.**
`uv run pytest -rs -q -p no:cacheprovider` → `2163 passed, 8 deselected, 1 warning in 186.14s (0:03:06)`; un `UserWarning` de Pydantic/LiteLLM (`ChatCompletionReasoningItem … ReadOnly`) sin efecto. `uv run pytest --collect-only -q` → `2163/2171 tests collected (8 deselected)`. `uv run pytest -m real_llm --collect-only -q` → 8 ids (2 + 6, ver E4-11).
`uv run ruff check .` → `All checks passed!`.

**A-2 Entorno de CI reproducido.** `git archive HEAD | tar -x -C <scratch>/ci-clone`; `UV_PROJECT_ENVIRONMENT=<scratch>/ci-venv uv sync --frozen` (26 s); `env -i … ANTHROPIC_API_KEY=sk-ci-not-a-key uv run --no-sync pytest -rs -q` → `2162 passed, 1 skipped, 8 deselected in 209.05s`, con `SKIPPED tests\corpus\test_uat_records.py:151: the stored responses live in data/, not versioned`; `… accepted gate` → `output_key cc22cc5ed0afcc6c … accepted by chat: S16 brief 5 verdict, 2026-11-26: OPEN`, exit 0; `ruff check .` → limpio. Copia en la carpeta de trabajo temporal, no en el repo.

**A-3 Git.** `git branch -a -vv`, `git branch --merged main` (18 ramas) / `--no-merged main` (`s15-ci-redcheck`), `git rev-list --left-right --count origin/<rama>...<rama>` (`s09`: `0 3`, `s15-llmops`: `0 5`, `s16-llmops`: `0 0`), `git log --merges main` (vacío), `git rev-list --all \| wc -l` → 142, `git ls-files \| wc -l` → 368, `git status --short` → vacío.

**A-4 CI remoto.** `gh run list --limit 6` → 4 `failure` (CI en `main`, `s16-llmops`, `s15-ci-redcheck`, `s15-llmops`) y 2 `success` de «Dependency Graph» de GitHub (no son el CI del repo). `gh run view 46040087871` → los tres jobs `lint`, `test` e `images`: «The job was not started because recent account payments have failed or your spending limit needs to be increased».

**A-5 Tope de coste.** `grep -rn -E "DAILY_COST_LIMIT|tope diario|0[,.]50|2[,.]00 USD|2 USD" …` fuera de CHANGELOG: `config.py:121 (0.5)`, `.env:42`, `.env.example:42` (`0.50`), `CLAUDE.md:213`, `ARCHITECTURE.md:1129,3045`, `RUNBOOK.md:414,423` → todos 0,50. Único resto: `app/config.py:120` («2 USD is about 600 answers a day»). `CHANGELOG.md:11` (cambio a 0,50) y `:144` (histórico, 2,00).

**A-6 Variables.** Script ad hoc: 40 campos de `Settings` ↔ `.env.example` ↔ `ARCHITECTURE.md`. Salida: los 40 están en `.env.example` con el mismo valor por defecto, salvo `LOG_LEVEL` (`.env.example`: `DEBUG`, código: `INFO`) y las 9 de E2-09 ausentes de `ARCHITECTURE.md`. `.env.example` tiene además `ANTHROPIC_API_KEY`, `EMBEDDING_MODEL`, `POSTGRES_PASSWORD`, `APP_DB_PASSWORD` que no son campos de `Settings` con valor por defecto.

**A-7 Código.** `grep -rn "TODO\|FIXME\|breakpoint\|pdb" app corpus frontend`; sonda de funciones públicas de `app/` con una sola referencia en todo el repo (AST + regex) → `search_chunks` (handler).

**A-8 Dependencias.** Para `yaml numpy networkx requests bs4 lxml docx psutil sentence_transformers httpx playwright`: imports (`app/corpus/scripts/frontend/tests`): `yaml 0/1/0/0/1`, `numpy 1/2/0/0/2`, `networkx 0/1/0/0/0`, `requests 0/2/10/6/3`, `bs4 0/1/0/0/0`, `lxml 0/0/0/0/1`, `docx 0/9/0/0/8`, `playwright 0/0/7/0/0`, `httpx 0/0/4/0/3`. `Dockerfile:22` `uv sync --frozen --no-install-project --no-dev`; `frontend/Dockerfile:19` `--only-group frontend`.

**A-9 `uv audit --frozen`.** Exit 1. «Found 117 known vulnerabilities and no adverse project statuses in 146 packages». Por paquete (entradas): `pillow 12.3.0` 62, `starlette 1.0.0` 10, `filelock 3.29.5` 9, `python-multipart 0.0.29` 8, `soupsieve 2.8.4` 8, `urllib3 2.7.0` 6, `anyio 4.13.0` 4, `certifi 2026.5.20` 2, `dnspython 2.8.0` 2, `mako 1.4.1` 2, `multidict 6.7.1` 2, `pydantic-settings 2.14.1` 1, `setuptools 84.0.0` 1. La herramienta es `experimental` («may change without warning»). Salida completa guardada en la carpeta temporal de la sesión, fuera del repo.

**A-10 Base de desarrollo (solo lectura, `docker exec rag-ecss-db psql`).** `documents` 26; `chunks` 13.695; `alembic_version` `0006_feedback`; tablas: `alembic_version, chunks, documents, feedback, lexical_corpus, lexical_stats, table_labels` (sin `request_log`); `feedback` 0 filas; `count(distinct input_fingerprint)` = 1 (`ab3fce8b5cb1a0d4`); `embedding is null` 0; `oversized` 2; `cite_text like ': %'` 42; cobertura de `section_title` por documento: la peor `ECSS-Q-ST-80C` 0,42 (511), siguiente 0,98.

**A-11 Datos y artefactos.** `data/processed/`: 26 `ECSS-*.json` + `chunks.json` + `embeddings.json` + `embeddings.npy` (13.876 × 1.536 `float32`) + `graph.graphml` + `references.json` (329). `embeddings.json`: `chunks_fingerprint ab3fce8b5cb1a0d4`, `model text-embedding-3-small`, `dimensions 1536`, `chunk_ids 13876`, `corpus_version 2026-08-04.91bc8116`. `golden_set.json`: `version 3`, `protocol_version 1.2`, 29 consultas, 1.203 juicios (683 relevantes). `accepted.json`: `output_key cc22cc5ed0afcc6c`, `golden_set_version 3`, `abstention_set_version 2`, `runs 3`, `recorded_on 2026-11-26`. `scripts.catalog check` → 13 válidas. `uat/records.jsonl` → 151 filas. `uv run python -m corpus.groundtruth.score` → `FAIL — precision 0.0% < 90%`.

**A-12 Superficie de la API (stack local).** `curl` a `127.0.0.1:8000`: `/docs`, `/openapi.json`, `/redoc`, `/api/v1/prompt`, `/api/v1/standards`, `/health/ready` → 200; `OPTIONS /api/v1/query` con `Origin: http://evil.example` → 405. `app/main.py:50-57` registra 6 routers + `RequestIDMiddleware`. Puertos de Compose en `127.0.0.1` (`db` 5432, `api` 8000, `frontend` 8501).

**A-13 Registros de operación.** `data/ops/ops_report_20261127T141808Z.md`: 3 peticiones, «today 0.0000 / 2.00 USD», avisos de identidad cambiada, de `output_identity_not_accepted` (1 petición con `b7seeded00000000`) y de valoraciones «Poor»/«Could be better» nuevas; proceden de la pila desechable de UAT, no de tráfico real.

---

## 8. Qué no se pudo establecer (INDETERMINADA, con lo que haría falta)

| Tema | Qué falta |
|---|---|
| Alcanzabilidad de las 117 vulnerabilidades (E3-08) | Una herramienta que cruce avisos con los módulos importados en el camino de petición; hoy solo hay lista por paquete |
| Primer bloque ~4 s y navegación 390 px (E1-06, E1-08) | Cronometría del front recién arrancado y capturas Playwright; no hay herramienta ni se escribe tooling nuevo en esta auditoría |
| Estabilidad de `a08`, de q10/q14 y q26 (E1-36, E1-37) | Otra pasada real (coste que declara el brief; aquí 0 llamadas) |
| p@k de retrieval con los 1.203 juicios (E4-20) | Reejecutar el arnés de retrieval: embebe las consultas (API de OpenAI) |
| Equivalencia de `references.py` con el extractor del grafo y su precisión (E1-24) | Etiquetado humano de las 49 filas de precisión restantes y de recall |
| Estado de las UAT pendientes de S11 y S12 (E1-35) | El chat; no están en `records.jsonl` |
| Límites de las consolas de Anthropic y OpenAI (E1-41) | Acción y confirmación de Salva |
| Datos de uso reales (Eje 4) | Un despliegue con tráfico; el stack de desarrollo no tiene `request_log` |
