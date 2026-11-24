# S15 — UAT del brief 1: producción en Compose

## Cómo se ejecutó

- **Desde cero:** proyecto de Compose aparte, `docker compose -p s15check -f docker-compose.yml`,
  con su propio volumen. Al acabar, `down -v --rmi local`.
- **El proyecto de Salva:** solo `stop` / `up`. Ni `down -v` ni otra cosa que tocara `pgdata`.
- **Frontera y captura:** `uv run --with playwright python -m scripts.s15_uat_1 browser`, sobre el
  front de producción de `s15check`.
- **Evidencia:** `data/groundtruth/generation/runs/uat_s15_1_20261124.json`, una clave por
  comprobación.
- **Capturas:** `data/groundtruth/uat/screens/s15/brief-1/`.
- **Registros:** 8, con `verdict = pending` (`records check`: 109 válidos). **Juzga el chat.**
- **Coste:** un embedding de `/search`. Las cuatro respuestas, del catálogo, a 0 USD.

**Estado de partida de la base de Salva:**

| Elemento | Valor |
|---|---|
| Revisión de alembic | `0006_feedback` |
| Documentos | 26 |
| Chunks | 13.695 |
| `lexical_corpus` | `ab3fce8b5cb1a0d4` / 13.695 |
| Etiquetas de tabla | 1.035 |
| Feedback | 0 |
| Roles | uno, `rag_ecss`, superusuario |

## Casos

| # | Caso | Premisa | Qué comprobó CC | Salida |
|---|---|---|---|---|
| 1 | `S15-1-from-scratch` | En un volumen vacío, `init` migra, crea el rol y carga desde artefactos; la API queda `healthy`, `ready` da 200, `/search` devuelve resultados y los chunks coinciden con los de la base actual | `up --wait` en 61 s. `init` sale con 0 en **41,6 s** | Ver el desglose |
| 2 | `S15-1-idempotent` | Un segundo `up` no recarga nada | `up` en 7 s, `init` en **4,4 s** | Ver el desglose |
| 3 | `S15-1-loopback` | Puertos solo en `127.0.0.1` | `docker compose ps`, `netstat` y `curl` desde la IP de la LAN | Ver el desglose |
| 4 | `S15-1-readiness` | Con la base parada, `live` 200 y `ready` no | `stop db` y las dos sondas | Ver el desglose |
| 5 | `S15-1-privilege` | El rol de la API no puede tocar el corpus, y un feedback por API se guarda | Sentencias con la credencial real del rol, desde el contenedor de la API, y feedback por API | Ver el desglose |
| 6 | `S15-1-boundary` | El navegador solo habla con el origen del front; ninguna imagen lleva `.env` ni secretos | Playwright, y búsqueda en las dos imágenes | Ver el desglose |
| 7 | `S15-1-dev-intact` | `docker compose up` sigue dando dev con recarga, y los datos de Salva siguen ahí | `up --build` sobre el proyecto `rag-ecss` (base + override) | Ver el desglose |
| 8 | `S15-1-capture` | El front de producción responde un ejemplo del catálogo | Captura en claro, a 1.440 px | `prod_answer_light_1440_top.png` |

### Desglose de las salidas

**1. Desde cero**

- `init` sale con código 0:
  - 6 migraciones, de base a `0006_feedback`;
  - `app_role_ready created=true`;
  - `ingestion_complete`: 26 documentos y 13.695 chunks, 181 marcadores descartados,
    `without_embedding=0`, huella `ab3fce8b5cb1a0d4`;
  - 1.035 etiquetas de tabla y 10.550 lexemas.
- **Salud:** 200 en las tres rutas.
  - `/health`: `healthy`
  - `/health/live`: `healthy`
  - `/health/ready`: `ready`
- **`/search` con q01:** 200 en 3,2 s, 5 resultados. El primero es E-ST-40C Rev.1 P.2.1, a distancia
  0,254.
- **Hash de contenido:** `md5` de chunk_id, texto, vector, documento y metadatos; aparte, el de las
  etiquetas de tabla.

  | Hash | Valor |
  |---|---|
  | Chunks | `224e1c80…` |
  | Etiquetas de tabla | `5d91b88e…` |

  **Idénticos a los de la base de Salva** (caso 7).

**2. Idempotencia**

- Ninguna migración.
- `app_role_ready created=false` y `corpus_already_loaded chunks=13695`.
- `pg_stat_user_tables` de `chunks`: 13.695 inserciones, 13.695 actualizaciones y 0 borrados. Son
  solo los de la primera carga.

**3. Loopback**

- Publicados: `api 127.0.0.1:8000`, `db 127.0.0.1:5432` y `frontend 127.0.0.1:8501`.
- `netstat`: los tres `LISTENING` solo en `127.0.0.1`.
- Desde `192.168.18.27`, la IP de la LAN: ningún puerto responde.

**4. Readiness**

- `/health/live`: **200** en 254 ms.
- `/health/ready`: **503** `unavailable` en 2,3 s. El log registra
  `readiness_failed error_type=TimeoutError`.
- Con la base arrancada de nuevo, `ready` da 200.

**5. Privilegio**

- Conecta como `rag_ecss_app`, con `rolsuper=false`.
- **Permitidas:** `SELECT` en `chunks` (13.695) y en `feedback`.
- **Rechazadas** (`InsufficientPrivilegeError`):
  - `DELETE FROM chunks`
  - `DELETE FROM documents`
  - `TRUNCATE chunks`
  - `DROP TABLE chunks` («must be owner»)
  - `UPDATE chunks`
  - `INSERT INTO table_labels`
  - `CREATE TABLE` («permission denied for schema public»)
  - `DELETE FROM feedback`
- **Feedback por API**, sobre una respuesta servida por el catálogo:
  - `perfect`: 200;
  - `could_be_better` sobre la misma respuesta: 200, `final: true`.
  - La fila queda guardada (`updated_at` > `created_at`).

**6. Frontera**

- **Antes del arreglo:** 102 peticiones.

  | Origen | Peticiones |
  |---|---|
  | `127.0.0.1:8501` | 94 |
  | `webhooks.fivetran.com` | 5 |
  | `data.streamlit.io` | 1 |
  | `blob:` | 2 |

  Las dos externas son la telemetría de Streamlit (`boundary_before_telemetry_fix.json`).
- **Después** (`gatherUsageStats = false`): todo a `127.0.0.1:8501`, 94 HTTP más el websocket
  `/_stcore/stream`, y 2 `blob:`.
- **`api_port_contacted`:** false en las tres ejecuciones.
- **Imágenes:** sin `.env` y sin patrones de clave ni la contraseña del rol en `/app`. Las
  variables solo son las de Python, y `docker history` está limpio.

**7. Dev intacto**

- `init`: `created=true`, `corpus_already_loaded`.
- La base sigue en `0006` con 26 / 13.695 / `ab3f…` / 1.035 etiquetas / 0 feedback.
- **Hashes iguales a los del caso 1.**
- API: `APP_ENV=development`, conectada como `rag_ecss_app`. Front: `FRONTEND_ENV=development`.
- `touch app/routers/health.py` → `WatchFiles detected changes… Application startup complete`, y
  `ready` da 200.
- Puertos en `127.0.0.1`.

**8. Captura**

- **Pregunta:** «How do reviews in an agile software development approach differ from the
  classical milestone reviews such as PDR and CDR?».
- Respuesta en 5,5–7,4 s (la espera mínima del front). Insignia «Complete answer», latencia y panel
  de fuentes, sin «Precomputed».
- Hay otra captura con el final de la respuesta: `prod_answer_light_1440.png`.

## Incidencias

- **Docker Desktop** tardó en arrancar y hubo que relanzarlo una vez.
- **El primer `up` de `s15check`** falló: el stack de Salva se había levantado solo y retenía el
  puerto 5432. Eso dejó la base de `s15check` sin red.

Se repitió desde cero tras bajarlo. Detalle en `S15-decisions-1.md` §8.

## Observaciones para el juicio

- **Caso 5.** Mide `UPDATE` en `feedback`, más allá del `INSERT`/`SELECT` del brief. Sin él,
  Postgres rechazaría el `ON CONFLICT DO UPDATE` de la sustitución. No lo medí quitando el permiso.
- **Caso 6.** Incluye un arreglo: la telemetría apagada. El chat decide si se conserva.
- **Caso 1.** Mide la reconstrucción en esta máquina, que tiene `data/processed/`. En una máquina
  sin esa carpeta, `init` falla con `guard_refused` y la API no arranca.

## Veredicto

Juicio del chat, 2026-11-24. **Brief 1 aceptado: 8/8 pass.**

| Caso | Veredicto | Razón |
|---|---|---|
| `S15-1-from-scratch` | pass | Una máquina limpia reproduce la base de Salva fila a fila (hashes de chunks y etiquetas idénticos), sin tokens. Es la promesa «arranca igual» cumplida también para los datos, con la reserva de abajo |
| `S15-1-idempotent` | pass | Segundo `up` sin migraciones ni carga, y `pg_stat` lo confirma con 0 inserciones nuevas. El criterio de «ya cargada» (una fila de `lexical_corpus` con la huella y el recuento) es correcto y barato |
| `S15-1-loopback` | pass | Los tres puertos escuchan solo en `127.0.0.1`, y desde la IP de la LAN no responde ninguno |
| `S15-1-readiness` | pass | `live` no depende de la base y `ready` sí, y se recupera sin reiniciar. Es justo la separación pedida |
| `S15-1-privilege` | pass | El rol no es superusuario y se le rechaza todo lo que no necesita. **Desviación aceptada:** `UPDATE` en `feedback` lo exige el `ON CONFLICT DO UPDATE` de la sustitución de valoraciones |
| `S15-1-boundary` | pass | 0 peticiones del navegador a la API y ningún secreto en las imágenes. **Arreglo aceptado y se conserva:** telemetría de Streamlit apagada. Mandaba datos de uso a terceros desde el navegador del usuario, y el producto no los necesita |
| `S15-1-dev-intact` | pass | `docker compose up` sigue siendo dev con recarga, y los datos y la huella de Salva siguen intactos |
| `S15-1-capture` | pass | Render de producción correcto: sin sidebar ni diagnósticos de dev, insignia «Complete answer», citas `[n]` y panel de fuentes. Indistinguible de una respuesta en vivo, como pide la decisión de producto |

**Reserva, que no bloquea:** la reconstrucción depende de `data/processed/` (~105 MB), que no está
en git. En una máquina sin esa carpeta, `init` falla cerrado (`guard_refused`), que es el
comportamiento correcto. **Decisión:** no se resuelve en S15. Se aplaza a la sesión de despliegue,
con disparador «desplegar en una máquina que no es la de Salva», y la salida preferida es publicar
el artefacto con su huella (release asset) en lugar de git LFS. Hasta entonces, el runbook (brief 3)
lo documenta como prerrequisito.

**Para el brief 2:** pasar los 8 registros de `pending` a `pass`, y excluir `data/` del contexto de
build en `.dockerignore`.
