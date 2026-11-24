# S15 — Decisiones del brief 1: producción en Compose

> **Hecho:** D1–D7, con las 8 comprobaciones de la UAT ejecutadas (`S15-uat-1.md`). Una máquina
> limpia levanta la forma de producción con un comando y reproduce la base actual **fila a fila**:
> mismo hash de chunks, vectores, metadatos y etiquetas de tabla.
>
> **Coste real ≈ 0:** un embedding de `/search`. Las cuatro respuestas de la UAT salieron del
> catálogo, a 0 USD.
>
> **Dos desviaciones del brief, con su porqué:**
> - `UPDATE` en `feedback` (§5);
> - un arreglo fuera de la parada de D7: la telemetría de Streamlit (§7).
>
> Commit en `s15-llmops`.

Cada entrada lleva su etiqueta: **[agnóstico]** vale para cualquier sistema desplegado en Compose;
**[dominio]** es propio de RAG-ECSS.

---

## 0. Qué comprobaba `/health` antes de tocarlo — [agnóstico]

Era `app/main.py`, `@app.get("/health")`, y devolvía `{"status": "healthy"}` **sin consultar
ninguna dependencia**: ni la base, ni el LLM, ni los embeddings. Lo usaban el `HEALTHCHECK` de la
imagen y el healthcheck de Compose de la API, así que «healthy» solo significaba «el proceso
responde». Una API sin base salía sana.

## 1. D1 — Puertos en loopback — [agnóstico]

- API `127.0.0.1:8000`, front `127.0.0.1:8501` y base `127.0.0.1:5432` (como ya estaba).
- Medido: con `netstat`, los tres escuchan solo en loopback; desde la IP de la LAN no responde
  ninguno.

## 2. D2 — Producción en el fichero base, desarrollo en el override — [agnóstico]

- **`docker-compose.yml` es producción:**
  - sin mounts ni `--reload`;
  - `APP_ENV` y `FRONTEND_ENV` a `production`.
- **`docker-compose.override.yml`** añade:
  - los mounts de `app/`, `frontend/` y el catálogo;
  - `--reload`;
  - los modos `development`.
- **`container_name` pasa al override.** Con nombres fijos en el fichero base, `-p s15check`
  chocaría con los contenedores de Salva. En dev los nombres siguen siendo `rag-ecss-*`; en
  producción son los de Compose (`<proyecto>-<servicio>-1`).
- **Retiro `FRONTEND_ENV=${FRONTEND_ENV:-development}`.** Era la forma de ver el front de
  producción sin forma de producción; ya no hace falta.
- **Consecuencia operativa:** producción y desarrollo no pueden estar levantados a la vez en el
  mismo host, porque publican los mismos puertos. Para la UAT paré el stack de Salva (`stop`, sin
  borrar nada) y lo volví a levantar al final.

## 3. D3 — Servicio `init` idempotente — [agnóstico, con lectura de dominio]

### Qué hace

- **Comando:** `sh -c "alembic upgrade head && python -m app.services.bootstrap"`.
- **Imagen:** la de la API, que gana `alembic.ini`, `migrations/` y los cinco módulos de `corpus/`
  que importa la ingesta: `identity`, `log_config`, `manifest`, `manifest.yaml` y `paths`.
- **Artefactos:** `data/processed/` se monta en solo lectura y nunca se copia a la imagen.
- **Orden de arranque:** `depends_on: db (service_healthy)`. La API, a su vez, espera
  `init: service_completed_successfully`.
- **Healthcheck:** desactivado en `init`, porque heredaría el de la imagen.

### Criterio de «ya cargada»

`lexical_corpus` tiene **una sola fila**, con la huella del sidecar (`embeddings.json`), y su
`n_chunks` es igual a `count(*)` de `chunks`.

- **Por qué basta:** esas estadísticas se escriben en la misma transacción que la carga, una fila
  por huella. Una sola fila con la huella correcta que cuenta todos los chunks solo puede venir de
  una carga terminada de esos artefactos.
- **Por qué es barato:** el camino «no hago nada» lee el sidecar (480 KB), no los 105 MB de chunks
  y vectores. Tarda 4,4 s en total.
- **Si no se cumple:** corre `ingestion.run(...)` entero, con sus cinco guardas y el filtro de
  marcadores.
  - Para reutilizarla, `_run(args)` pasa a llamarse `run(dry_run=, batch_size=)`. Es el único
    cambio en la ingesta.

### Matiz sobre «artefactos derivados versionados»

`data/processed/` **no está en git** (`.gitignore`). Está versionado por huella, no por control de
versiones. Una máquina limpia necesita esa carpeta copiada.

No lo resuelve este brief: lo dejo en §7 de `ARCHITECTURE.md` y en las pendientes de `CLAUDE.md`.
Las salidas son subirlo a git LFS o publicarlo como artefacto con su huella.

### Medido

| Ejecución | Duración de `init` | Qué hizo |
|---|---|---|
| Volumen vacío | 41,6 s | 6 migraciones, rol creado y 13.695 chunks (181 marcadores descartados) |
| Segundo `up` | 4,4 s | Sin migraciones ni carga |
| Base de Salva | — | Creó el rol y vio la carga hecha (`corpus_already_loaded`) |

## 4. D4 — `uv` fijado — [agnóstico]

- **Versión:** `ghcr.io/astral-sh/uv:0.11.15`, la del `uv` local con el que se mantiene `uv.lock`.
  El lockfile no registra la versión de `uv` que lo escribió; solo lleva su `revision` de formato.
- **Las dos imágenes**, también la del front, aunque el brief nombraba «el Dockerfile»: el porqué
  de D4 vale igual para las dos.
- **La base `python:3.11-slim`** sigue flotando en el parche, como pide el brief. Hoy es 3.11.18.

## 5. D5 — Mínimo privilegio — [agnóstico]

### Mecanismo: el paso `init`, no un script de `docker-entrypoint-initdb.d`

Los scripts de `initdb.d` solo corren cuando se crea el volumen, así que no servían para el
volumen actual de Salva. `init` corre siempre y como propietario. Así:

- crea el rol, o le reasigna la contraseña si ya existe;
- aplica `REVOKE ALL ON ALL TABLES IN SCHEMA public` y después los `GRANT`.

El resultado es exacto, no acumulativo. La contraseña la cita Postgres (`format('… PASSWORD %L')`)
y se ejecuta con `exec_driver_sql`, para que un `:` de la contraseña no se lea como parámetro.

### Qué permisos

- **`SELECT`** en todas las tablas de `Base.metadata` salvo `feedback`.
- **`SELECT, INSERT, UPDATE` en `feedback`.**
  - **Desviación:** el brief decía `INSERT` y `SELECT`. El feedback se guarda con
    `INSERT … ON CONFLICT DO UPDATE`: sustituir una valoración, o bajar una «Perfect» con
    comentario, exige `UPDATE`.
  - La UAT lo ejercita: valoración `perfect` y después `could_be_better` sobre la misma respuesta.
- **Sin secuencias:** `feedback` usa `response_id` como clave, no un `BIGSERIAL`.
- **Una tabla nueva** queda de solo lectura para la API, salvo que se declare en
  `bootstrap.WRITABLE_TABLES`.

### Contraseñas

- Llegan de `.env` por interpolación de Compose (`${…:?}`), y Compose no arranca sin ellas. El
  fichero base no lleva ningún literal.
- **`.env` de Salva:**
  - `POSTGRES_PASSWORD=rag_ecss`. Debe ser la del volumen existente: Postgres solo la aplica al
    crear el volumen.
  - `APP_DB_PASSWORD`, aleatoria (`secrets.token_urlsafe(24)`).
  - Copia previa del `.env` en `%TEMP%\env.backup.s15`.
- **`.env.example`:** `rag_ecss` (coherente con su `DATABASE_URL`) y `change_me_app_password`.

### Desarrollo también conecta como `rag_ecss_app`

Lo elegí así para que un permiso que falte falle en dev antes que en producción. Las herramientas
del host (alembic, ingesta, arneses) siguen con la `DATABASE_URL` de `.env`, que es la del
propietario.

### Único cambio en la base de Salva

El rol `rag_ecss_app` y sus permisos. Datos, revisión de alembic y huella siguen igual
(comprobación 7).

## 6. D6 — `/health/live` y `/health/ready` — [agnóstico]

- **Dónde:** `app/routers/health.py`, fuera de `/api/v1/`.
- **`live` (y su alias `/health`):** no toca nada. Un test lo fija con una base que lanza
  excepción.
- **`ready`:** `SELECT 1` dentro de `asyncio.timeout(2.0)`.
  - Captura `TimeoutError`, `OSError` y `SQLAlchemyError`, y responde 503
    `{"status": "unavailable"}` con `readiness_failed` en el log.
  - Elegí 2 s, por debajo del `timeout: 5s` del healthcheck: una sonda que espera tanto como una
    petición escondería una base lenta.
- **Quién usa `ready`:** el `HEALTHCHECK` de la imagen y el healthcheck de Compose de la API.
- **Front:** healthcheck sobre `/_stcore/health`, con el `urllib` de Python, porque la imagen slim
  no trae `curl`.
- **Medido con la base parada:** `live` 200 en 254 ms; `ready` 503 en 2,3 s, por timeout. Al volver
  la base, `ready` da 200 sin reiniciar la API: `pool_pre_ping` renueva la conexión.

## 7. D7 — Frontera — [agnóstico]

### La API nunca recibe al navegador

- **Lectura estática:** `answer.js` no hace `fetch`, no abre sockets y no conoce URLs.
- **Medida con Playwright:** 0 peticiones a `:8000`.

### Desviación: la telemetría de Streamlit

La primera medida no cumplía «todas al origen del front». El navegador enviaba la telemetría de
uso de Streamlit (`browser.gatherUsageStats`, activo por defecto):

- 1 petición a `https://data.streamlit.io`;
- 5 a `https://webhooks.fivetran.com`.

No era el caso de parada del brief, que es un componente llamando a la API. D7 dice «sin cambiar
nada salvo que falle», y aquí fallaba. Lo arreglé con una línea en `frontend/.streamlit/config.toml`
(`[browser] gatherUsageStats = false`), por el mismo motivo por el que las fuentes se autoalojan:
redes corporativas y nada de terceros.

**Tras el arreglo:** 94 peticiones HTTP y 1 websocket, todos a `127.0.0.1:8501`, más 2 `blob:`
locales. **Si el chat prefiere conservar la telemetría, es revertir esa línea.**

### Imágenes

- **Ninguna lleva `.env`:** ya lo excluía `.dockerignore`.
- **Sin secretos en `/app`:** ni patrones de clave (`sk-…`) ni la contraseña del rol.
- **Variables de la imagen:** solo las de Python. `GPG_KEY` es la huella pública de firma de
  CPython, no un secreto.
- **`docker history`:** ninguna capa menciona secretos.

### Reserva

`.dockerignore` no excluye `data/`, así que el contexto de build arrastra `data/` (crudos incluidos)
aunque ningún `COPY` lo use. No es un riesgo de secreto, pero alarga cada build. Fuera de alcance:
no lo toqué.

## 8. Incidencias de la ejecución — [agnóstico]

### Docker Desktop no arrancó a la primera

El motor devolvía 500 durante varios minutos y la aplicación acabó cerrándose sola. El log
registra un *panic* de `com.docker.build` al escuchar eventos. Al relanzarla, el motor respondió
en 20 s.

### El stack de Salva se levantó solo

Al arrancar Docker Desktop, sus contenedores volvieron solos (`restart: unless-stopped`) con la
configuración vieja. Esa configuración publicaba la API y el front en `0.0.0.0`.

- Su base retenía `127.0.0.1:5432`, y el primer `up` de `s15check` falló al publicar el puerto.
- Ese fallo dejó `s15check-db-1` creado **sin red**, y `init` no resolvía `db`.

**Arreglo:** `docker stop` de los contenedores de Salva, `down -v` de `s15check` (mi proyecto, con
su propio volumen) y otra vez desde cero. **Lección para el runbook (brief 3):** un `up` que falla
al publicar un puerto puede dejar contenedores creados y sin red; hay que bajarlos antes de
reintentar.

## 9. Lo que queda, con su motivo

| Pendiente | Motivo |
|---|---|
| `data/processed/` fuera de git | Decisión de producto y almacenamiento, no de este brief |
| `corpus/RUNBOOK.md` §12 no menciona `init` | `corpus/` está congelado; lo cuenta `ARCHITECTURE.md` §6 |
| `COMMANDS.md` desfasado (aún nombra redis y `/health` como única sonda) | Fuera de los entregables. Candidato a absorberse en el runbook del brief 3 |
| Secretos como variables de entorno (visibles con `docker inspect`) | Aceptable en un solo host (`S15-resumen.md` §4); en cloud, gestor de secretos |
| `data/` en el contexto de build | §7: no es un riesgo de secreto, solo tiempo de build |
| El stack de Salva queda levantado en dev con la configuración nueva | No hay nada que deshacer: es su flujo de siempre |
