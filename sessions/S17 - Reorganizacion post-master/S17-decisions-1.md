# S17 · Brief 1 — Decisiones y resultado

**Rama:** `s17-reorganizacion` (desde `main` @ `35158dc`). **Un commit.** **Coste LLM real: 0,00313 USD**,
una sola llamada, el humo de `scripts.smoke` de la Tarea 4 (el catálogo ya no servía: la Tarea 5 cambió
la clave). Pruebas en `S17-uat-1.md`.

## 1. Mapa ID de auditoría → issue

Repo `salvalcaraz080/RAG-ECSS`. **75 issues**: F0 11, F1 14, F2 5, F3 15, F4 4, `watch` sin milestone 26.
Las de F0 que son tareas de este brief (#1–#6) las cierra el commit (`closes #1 … #6`); #7–#11 son
acciones de Salva o del chat y quedan abiertas.

| ID de auditoría | Issue | Nota |
|---|---|---|
| **Tareas del brief** | #1 T0 · #2 T1 · #3 T2 · #4 T3 · #5 T4 · #6 T5 | milestone F0 |
| E3-01 | #31 | S1, F3, primer brief |
| E1-11 | #46 | S1, F4, gatillo: tráfico real |
| E1-X1, E1-X2, E1-X4, E1-X5, E1-15a, E1-20, E1-39, E1-43, E1-44 (push), E1-45 (Partial), E1-47, E1-48, E1-49, E1-32 | #3 | Cerrar y corregir los docs: sin issue propia |
| E2-01 … E2-04, E2-07 … E2-11, 2b | #3 | |
| E2-05 (README), E2-06 (`COMMANDS.md`), 2c opción A | #2 | |
| 2c opción B / C | #71 / #72 | `watch`, con su gatillo |
| E1-X3 | #23 (a08), #24 (q10/q14), #25 (q26) | F1, `eval` |
| E1-35 | #7 | F0, tarea del chat |
| E1-38 / E3-13 | #5 | Tarea 4 |
| E1-07 | #14 | F1, con la generalización del parser |
| E1-05 · E1-25 · E1-26 · E1-28 | #15 | F1, un solo re-embebido |
| E1-24 / E4-09 | #26 | F2, primera tarea |
| E1-30 / E1-01 | #67 / #68 | `watch` (F3 condicional) |
| E1-02 · E1-16 · E1-19 · E1-21 | #19 · #20 · #21 · #22 | F1, `eval` |
| E1-37 | #24, #25 | |
| E1-10 | #16 | F1, versiones |
| E1-33 | #48 | F4 |
| E1-04, 06, 08, 09, 12, 13, 17, 18, 22, 23, 27, 29, 34, 40, 42, 46, 50 | #50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66 | `watch`, una issue por id (no una sola para las 17: la lista de deuda es esa) |
| E1-14 / E3-12 | #69 | `watch`, gatillo: segunda réplica |
| E1-31 / E3-16 | #41 | F3 |
| E1-41 | #9 | `salva` |
| E3-02 · E3-03 · E3-04 | #32 · #33 · #34 | F3 |
| E3-05 | #40 | F3 |
| E3-06 (`LOG_LEVEL`) · E3-07 | #4 | Tarea 3 |
| E3-08 | #35 | F3 |
| E3-09 / E5-04 | #36 | F3 |
| E3-11 | #37 | F3 |
| E3-14 / E3-15 | #38 | F3 |
| E3-17 | #8 | `salva`, F0 |
| E3-18 / E5-07 | #11 | `salva`, F0 |
| E3-19 / E3-20 | #39 | F3 |
| E4-12 / E4-13 | #47 | F4 |
| E4-14 | #6 | Tarea 5 |
| E4-15 | #70 | `watch` |
| E4-19 / E4-20 | #18 | F1 |
| E5-02 · E5-03 | #4 | Tarea 3 |
| Roadmap F0 (tag, límites) | #10 · #9 | `salva` |
| Roadmap F1 | #12 … #18 | |
| Roadmap F2 | #26 … #30 | |
| Roadmap F3 | #31, #42 … #45 (más las de la auditoría) | |
| Roadmap F4 | #46 … #49 | |

**Sin fila en el triaje, creadas como `watch` para no perder su detalle** (§7 de `ARCHITECTURE.md` las
llevaba): E1-03 (#73, calidad del primer turno con sus ids q01…q29), E1-15b (#74, huecos tipados),
E1-45 `normative` (#75, tooltip).
**Sin issue:** E1-15a, E1-20, E1-39, E1-43, E1-44 (push), E1-45 (Partial), E1-47, E1-48, E1-49 y las
contradicciones X1/X2/X4/X5 (cerradas en los docs, #3); E3-10, E5-01, E5-05, E5-06, E5-08 (sin acción),
E4-16, E4-17, E4-18 y E2-11 (sin fila en el triaje; E2-11 es identidad de datos por diseño y no hay
nada que corregir: el `skipif` de `data/` ya está declarado en CI).

**Project «RAG-ECSS» (tablero): no creado.** El token de `gh` no tiene el scope `project`. Comando para
Salva, y después crear el Project en `github.com/salvalcaraz080?tab=projects` con vista de tablero
(Backlog · Ready · In progress · Review · Done) y añadir las issues con `gh project item-add`:

```
gh auth refresh -s project
gh project create --owner salvalcaraz080 --title "RAG-ECSS"
```

## 2. Qué se movió

- **`.claude/CLAUDE.md`**: 626 → 240 líneas. Sale el «Estado actual» entero (estado → `ARCHITECTURE.md` §0;
  narrativa de sesión → desaparece, ya está en el CHANGELOG), la nota de numeración de módulos y la
  lista de «Decisiones pendientes» (→ issues). Se queda: qué es el proyecto (sin «máster»), un bloque
  nuevo de **invariantes** (lo que ya contaba el «Estado» y condiciona el código), mapa, stack,
  convenciones (con la regla de no citar módulos ni sesiones), tests, dependencias, variables, dominio,
  una sección de deuda que remite a las issues, **«Cómo se trabaja»** reescrito y el checklist. 240 y no
  ~200: lo que sobra sobre el objetivo son invariantes y reglas de tests que no quise perder; si Salva
  prefiere 200, se recortan esas dos secciones.
- **`ARCHITECTURE.md`**: §0 nuevo; §2 reducido a un párrafo; §7 reducido a un párrafo y 8 límites con
  su issue (el resto, a las issues); las nueve variables que faltaban en §6 (E2-09); fuera las citas a
  `SNN-decisions-*`, `pre-M6-decisions-*`, M1/M2/M3/M6 y «máster». 3.220 → 3.103 líneas. `§4` y `§5`
  no se tocan salvo lo anterior (opción C aplazada).
- **`README.md`**: estado sin «M2», `QueryResponse` real abreviado, Setup con las variables obligatorias.
- **Duplicados de cifras**: sustituidos por referencia a §0 en `ARCHITECTURE.md` (chunks, 166,5 s, tope),
  `RUNBOOK.md` (chunks, 166,5 s, 0,50) y `corpus/RUNBOOK.md` (huella, chunks). Se queda la **tabla de
  variables de §6** con sus defaults: es la referencia de configuración, no una cifra de estado.
- **`corpus/RUNBOOK.md`**: sin «brief»/«SNN»/S07/S16; la lista de lo que mueve la clave incluye
  `LLM_FALLBACK_MODEL`; §12 menciona por fin el servicio `init` (E1-32).
- **Código y tests (E2-10)**: 10 sitios, solo comentarios y un nombre de test (`…of_the_brief_is…` →
  `…is_registered…`): los 7 de la auditoría más `corpus/chunk_all.py` («briefs 2 and 3») y
  `corpus/diagnostics/inspect_graph.py`, que `grep` encontró y la auditoría no. Más el comentario de 2 USD
  de `app/config.py` (E2-01).
- **`scripts/archive/`** (E5-02): 18 scripts de sesión y 7 `output_*.txt` con `git mv`; sus imports cruzados
  se reescriben a `scripts.archive.*` y la `ROOT` de `pre_m6b_uat_2b` a `parents[2]`. Ningún test ni CLI
  importa alguno, así que no se quedó ninguno. Los scripts que **escriben** esos `output_*.txt`
  (`clause_coverage`, `latency_baseline`, `lexical_checks`, `query_examples`) siguen en `scripts/` y los
  regenerarían ahí, sin tracking. No son de la lista de E5-02 y no se tocan.
- **`.env.example` (E3-07)**: `POSTGRES_PASSWORD` y la contraseña de `DATABASE_URL` → `change_me_owner_password`;
  `LOG_LEVEL=INFO`. El `.env` de Salva no se toca (su volumen conserva su contraseña).
- **`playwright`** (E5-03) al grupo `dev` (`1.65.2`); `uv.lock` regenerado.

## 3. Cifras que entran en `ARCHITECTURE.md` §0

Documentos, chunks en el fichero y en la base (y los 181 descartados), vectores y modelo, huella y versión
del corpus, chunks sobre la ventana (**382** con `count_tokens` sobre el texto citable —269 tablas, 97
secciones, 14 notas, 2 requisitos—, **779** con `token_count`, **2** `oversized`: E2-08, reproducido
con las dos fórmulas), migración vigente, golden set (**29 / 1.203 / 683**: E2-03), retrieval de referencia
con su aviso de que se midió con 1.057 juicios, y `names_standard_xref` p@k **0,21** (E1-X5; la cifra
0,49 → 0,39 desaparece de §7 y queda en el CHANGELOG), abstención, evaluación aceptada, identidad de salida
del código, catálogo, latencia por etapas, modelos, presupuestos de tokens, longitud de pregunta,
timeouts (166,5 s), tope (0,50), retención, retrieval por defecto y tests (2.163 + 8). Cada una con su
fuente. **No he movido** a §0 los parámetros de calibración que viven dentro de la explicación de una
decisión en §5 (p. ej. la puerta 0,3758 con su p@k de calibración): son parte del argumento, no del estado.

## 4. Tarea 5: `LLM_FALLBACK_MODEL` en la clave

- **`output_key`**: `cc22cc5ed0afcc6c` → **`bd42221b07a23663`**. Identidad completa (`code_identity()`):
  `input_fingerprint ab3fce8b5cb1a0d4`, `embedding_model text-embedding-3-small`, `prompt_digest
  e03e3e0b6f543933ed8e8a14a0cdb11598cb7d96621f8b1d93f882555edacf06` y `settings`: `GENERATION_GAP_KINDS on`,
  **`LLM_FALLBACK_MODEL gpt-6-luna`** (nuevo), `LLM_MODEL claude-haiku-5-5`, `MAX_INPUT_TOKENS 30000`,
  `MAX_OUTPUT_TOKENS 16000` y los 22 `RETRIEVAL_*` de siempre (sin cambios).
- **Gate `CLOSED`**, como se preveía: `component changed: settings.LLM_FALLBACK_MODEL`, salida 1.
  `accepted.json` **no se ha tocado**; la aceptación la registra Salva tras el veredicto del chat, sin pasada
  real (la salida servida no cambia). Para registrarla hace falta un comando que hoy no existe
  (ver abajo).
- **Catálogo**: `catalog check` → «key bd42221b07a23663 · 13 entries · **13 not valid**» (las 13).
  **`catalog recompose` no basta**: recompone el texto guardado pero no reescribe `validity_key` ni
  `identity` de cada entrada, que es lo que `check` compara. Hace falta re-clavar las 13 entradas con la
  clave nueva, y hoy el único camino es `generate` + `approve` (con coste) o una edición del JSON. Como la
  salida servida no cambia, lo razonable es un pequeño comando `catalog rekey` que solo permita pasar de
  una identidad aceptada a otra que difiere en componentes declarados como «no cambian la salida». **Es una
  decisión del chat**, no se ha implementado. Mientras tanto, en dev y en producción las 13 respuestas
  del catálogo se sirven en vivo y los ejemplos siguen ofrecidos.
- Sin cambios en el arranque: `output_identity_not_accepted` se registrará hasta que se acepte.

## 5. Tarea 4: base de dev

`init` no bastó la primera vez: la imagen `rag-ecss-init` tenía 3 días y **no monta `migrations/`**, así que
`alembic upgrade head` no veía 0007/0008. Se reconstruyó (`docker compose build init`) y se volvió a lanzar
(`docker compose run --rm init`): `0006 → 0007 → 0008`, el rol con `INSERT` en `request_log` y `SELECT` en
la vista, corpus ya cargado (`corpus_already_loaded`, 13.695). Detalle y humo en `S17-uat-1.md`.
Advertencia para el runbook (queda escrita en `corpus/RUNBOOK.md` §12): tras tocar migraciones hay que
reconstruir la imagen de `init`.

## 6. Ramas mergeadas que se pueden borrar (E5-07, decide Salva)

Locales, todas dentro de `main`: `pre-m6-grafo`, `pre-m6b-calidad`, `s04-productos-ia-avanzados`,
`s05-funcionalidades-avanzadas`, `s06-data-driven-IA`, `s07-embeddings-vectores`, `s08-bdd-vectoriales`,
`s09-fundamentos-RAG`, `s10-tecnicas-retrieval`, `s11-generacion-calidad`, `s12-agentes`,
`s12-intro-agentes-IA`, `s13-orquestacion-agentes`, `s14-sistemas-multi-agente`, `s15-llmops`,
`s16-llmops`, `ux-frontend`. `s15-ci-redcheck` **no** está mergeada (temporal) y las remotas `origin/*`
equivalentes siguen ahí. No se ha borrado ninguna.

## 7. Para Salva

- **`COMMANDS.md`** (no está en git, no se ha tocado) ha quedado obsoleto (E2-06): remite a un «Flujo de
  cierre de sesión» que ya no existe en `CLAUDE.md`, describe las ramas como `sesion-NN` (ahora
  `sNN-<objetivo>`), se presenta como «proyecto del máster LIDR» y su flujo asume la tabla de reglas
  antigua.
- Tarea 0: falta el Project (comando arriba). El CI remoto no se desbloquea hasta la facturación (#8).
- **Residuos de «brief» que se quedan, por diseño**: `corpus/groundtruth/uat/records.py` y
  `scripts/ux_uat_records.py` (el campo `brief` y `--brief N` son identidad de datos de los registros de
  UAT), `scripts/ux_captures.py` (escenas `brief1…brief7` de la UX) y `scripts/archive/*`.

## 8. Líneas finales de `CLAUDE.md`

Ver `S17-uat-1.md` (medidas) y el propio fichero; las secciones finales son «Deuda y límites conocidos»,
«Cómo se trabaja» (con la tabla de reglas: Alcance, Llamadas reales, Identidad de salida, UAT, Commits,
Paradas, Arranque, Cierre) y el «Checklist de fin de sesión», de 7 casillas.
