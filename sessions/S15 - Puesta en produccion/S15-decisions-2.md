# S15 — Decisiones del brief 2: CI mínimo

> **Hecho:** D1–D7. Workflow de tres jobs en `.github/workflows/ci.yml`, sin secretos. Commit
> `e192325` en `s15-llmops`, ya subido. **Coste real: 0.**
>
> **Lo que falta: la prueba en remoto, aplazada a diciembre.** Las dos ejecuciones se leyeron con
> `gh`, pero ningún job llegó a arrancar. La cuenta agotó los minutos gratuitos de Actions del mes
> y se renuevan en diciembre. El workflow sigue sin probarse en GitHub. Ver §8.
>
> **Hallazgo:** la suite de contrato **no** daba el mismo veredicto en un clon con solo
> `ANTHROPIC_API_KEY`, que es justo la invariante de `CLAUDE.md` y el entorno de CI. Fallaban
> 3 tests, por fragilidad o fuga de los propios tests, no del código. Arreglado (§3).

Etiquetas: **[agnóstico]** vale para cualquier CI de un sistema LLM; **[dominio]** es propio de
RAG-ECSS.

---

## 1. D1 — Un workflow, tres jobs — [agnóstico]

- **Disparadores:** `push` en todas las ramas (`branches: ["**"]`) y `pull_request`.
- **Permisos:** `permissions: contents: read`.
- **Entorno:** `uv` 0.11.15 con `enable-cache`, y Python 3.11 desde `setup-uv`.

| Job | Qué hace | Por qué así |
|---|---|---|
| `lint` | `uv sync --frozen --only-dev` y `uv run --no-sync ruff check app tests` | Es el comando de `COMMANDS.md`. `--only-dev` instala solo pytest, httpx y ruff, sin el proyecto, así que es rápido. Sin `ruff format --check`, porque no se usa en local |
| `test` | `uv sync --frozen` y `uv run --no-sync pytest -rs` | El `addopts` ya excluye `real_llm`. `-rs` lista cada salto con su motivo (D3) |
| `images` | `compose config -q` de las dos formas, y luego build de las dos imágenes con `docker/build-push-action`, `push: false` y caché `type=gha` por imagen | Ver §5 |

### Lint en verde de partida

`ruff check app tests` tenía 2 errores (E402) en `app/main.py`. Esos imports van después de
`configure_logging` **a propósito** y lo explica su comentario. Los marqué con `# noqa: E402` en vez
de reordenarlos.

`corpus/` y `scripts/` también pasan ruff, pero no van en el comando de CI porque el brief pide el
comando de hoy. Ampliarlo a `ruff check .` costaría lo mismo y es una línea, por si el chat lo
quiere.

## 2. D2 — Sin secretos reales — [agnóstico]

- El job `test` define **solo** `ANTHROPIC_API_KEY=sk-ci-not-a-key`. No hay `OPENAI_API_KEY` ni
  ningún secreto en GitHub.
- **Por qué solo esa clave:** `CLAUDE.md` exige que la suite de contrato dé el mismo veredicto
  «en un clone con solo `ANTHROPIC_API_KEY`». CI es exactamente ese clon, y es lo que destapó §3.
- **El guard de red, activo en CI:** `tests/test_network_guard.py` corre en la suite y solo pasa si
  el guard bloquea, porque afirma `NetworkBlockedError`. Lo comprueba sobre socket, DNS, el bucle
  async y **el Router real**. Si el guard estuviera inactivo en CI, esos tests se pondrían rojos.

## 3. Hallazgo: la invariante «solo `ANTHROPIC_API_KEY`» no se cumplía — [agnóstico]

Lo medí en un clon limpio de la rama, en el scratchpad (sin `data/` ni `.env`), con `env -i` y
solo la clave falsa de Anthropic. Resultado: **3 fallos.** Con `OPENAI_API_KEY` también falsa,
0 fallos: por eso no se veían en local.

| Test | Causa | Arreglo |
|---|---|---|
| `test_network_guard.py::test_the_real_router_cannot_reach_a_provider` | **Fuga de estado entre tests** (ver abajo) | El fixture guarda una copia profunda de `model_list` **antes** del mock y restaura esa |
| `test_llm_service.py::TestLayering::…imports_neither_db…` | Compara el stdout entero de un subproceso con `"[]"`. Sin `OPENAI_API_KEY`, `llm_wrapper` escribe por stdout dos warnings de arranque (`moderation_disabled_no_openai_key`, `openai_fallback_disabled`) delante del resultado | Compara la última línea |
| `test_rerank.py::test_app_never_imports_sentence_transformers_nor_torch` | La misma fragilidad. Además el resultado esperado era la cadena vacía | El subproceso imprime `imported:<lista>` y se compara la última línea |

### La fuga del primer test, paso a paso

Ocurre en el fixture `mock_deployments` de `test_llm_wrapper.py`, en su rama «sin clave de OpenAI»:

1. Pone `mock_response` en el dict del primario.
2. Inyecta el fallback con `set_model_list([...])`, y el Router copia los deployments con el mock
   dentro.
3. En el teardown, `set_model_list(original)` corre **antes** de que `monkeypatch` deshaga el
   `setitem`. El Router se queda con un primario que siempre responde «primary answer».

El test del guard, que corre después, ya no ve el error de red. Solo ocurre sin `OPENAI_API_KEY`,
porque con la clave el fixture no toca el `model_list`.

### Alcance

No son tests nuevos ni cobertura nueva: es que los existentes corran en el entorno que CI y la
invariante exigen. **Medido tras el arreglo**, en el clon con solo la clave de Anthropic: **1.945
pasados y 1 saltado**. En local, con `.env` y `data/`: 1.946 pasados.

## 4. D3 y D4 — Lo que no está en git, y Postgres — [dominio]

**Inventario medido, no supuesto:** suite completa en el clon sin `data/`.

- **Un solo test se salta:** `test_uat_records.py:151`,
  `test_every_record_points_at_a_stored_response`. Ya tenía su `skipif` con motivo explícito:
  «the stored responses live in data/, not versioned».
- **Peso:** el 0,05 % de la suite, lejos de la parada del 10 %.
- **Contrato de `/query`:** no toca nada; es un test de integridad de los registros de UAT.
- Los otros tests que nombran rutas de `data/` (`test_ingestion`, `test_chunk_consumption`,
  `test_notfound_diagnosis_script`) usan ficheros temporales y pasan sin `data/`.
- **No hacía falta un marcador nuevo.** Con `-rs`, el resumen de pytest en CI muestra el salto y su
  motivo.

**D4:** ningún test de la suite usa Postgres: pasa entera sin base. Así que **no se añade
`services: postgres`**.

## 5. D5 — Validar Compose — [agnóstico]

El job `images` hace `cp .env.example .env` y después `docker compose -f docker-compose.yml config -q`
y `docker compose config -q`.

- **Los valores falsos son los de `.env.example`.** Así el CI comprueba además que `.env.example`
  trae todo lo que exigen los `${…:?}`. Si alguien añade una variable obligatoria a Compose y no al
  ejemplo, CI se pone rojo.
- **Medido en el clon:**
  - las dos formas validan con `.env.example`;
  - sin `.env`, falla con «required variable POSTGRES_PASSWORD is missing a value».
- **Por qué copiar `.env`:** `env_file: .env` también lo exige `config`, no solo la interpolación.

## 6. D6 — `data/` fuera del contexto de build — [agnóstico]

Una línea en `.dockerignore`, comentada.

| Contexto de build | Antes | Después |
|---|---|---|
| API | 280,5 MB | 7,5 MB |
| Front | 280,5 MB | 7,5 MB |

**Cómo se midió:** constructor clásico (`DOCKER_BUILDKIT=0`, «Sending build context»), que envía el
contexto entero en cada build. BuildKit lo transfiere de forma incremental y no da una cifra
comparable. Las imágenes de prueba se borraron.

## 7. D7 — Duración — [agnóstico]

**Sin medir en remoto** (§8). En local:

- suite completa: 37–63 s;
- lint: 1 s.

El job lento será `images` en la primera ejecución, sin caché de capas: dos builds con `uv sync` de
todas las dependencias (litellm, numpy, streamlit…).

## 8. Lo que no pude hacer, y por qué

- **Probar el workflow en remoto.** Partes de la UAT afectadas:
  - el verde de `s15-llmops`, con su duración por job (D7) y su resumen de pytest;
  - el rojo de `s15-ci-redcheck` por ruff y por el test.

  **Por qué:** al principio CC no podía leer Actions (repo privado, sin `gh`), hasta que Salva
  instaló `gh` e hizo login. Con `gh` se vio que los seis jobs de las dos ejecuciones
  ([45381106435](https://github.com/salvalcaraz080/RAG-ECSS/actions/runs/45381106435) y
  [45381185086](https://github.com/salvalcaraz080/RAG-ECSS/actions/runs/45381185086)) acabaron en
  rojo en 1–2 s **sin arrancar**. GitHub lo anota así: «recent account payments have failed or
  your spending limit needs to be increased». Salva confirma que agotó los minutos gratuitos del
  mes. Ese rojo no dice nada del workflow.

  **Salida:** en diciembre, `gh run rerun` de las dos ejecuciones, sin commits ni push, y se
  completa `S15-uat-2.md`.
- **Borrar `s15-ci-redcheck`.** Se queda en local y en remoto hasta el `rerun`. Después,
  `git branch -D` y `git push origin --delete`.
- **Para el futuro.** Cada push a cualquier rama gasta minutos: el disparador es `branches: ["**"]`.
  Con los minutos agotados, todo lo que se suba este mes saldrá en rojo por facturación. Restringir
  los disparadores, o hacer público el repo, es decisión de Salva.

## 9. Otros

- **Veredictos de la UAT 1:** el chat escribió `pass`, pero el modelo de registro solo admite
  `ok | ko | partial | spurious | pending`. Los transcribí como **`ok`**, con `judge = chat` y la
  razón de la tabla. Ahora hay 8 `ok` y `records check` da 109 válidos.
- **Push de un workflow:** el token de git de Salva tiene el scope `workflow`, porque el push con
  `.github/workflows/` entró sin rechazo.
- **Sin protección de ramas:** CI informa, no bloquea merges. Es decisión de Salva.
