# S15 — Brief 1: producción en Compose

> Rama `s15-llmops`, nueva y creada desde `main` (`1365769`).
> **Coste real ≈ 0.** No se llama al LLM; el único gasto posible son los embeddings de `/search`
> en la UAT, que son céntimos.
> Contexto: `S15-resumen.md` §4, §6 y §7 (huecos H1–H5).

## Objetivo

Que el sistema arranque igual en una máquina limpia con un solo comando y en forma de producción,
con la frontera pública/privada materializada en la configuración: solo el front es la puerta, y la
API y la base son privadas.

## Restricciones

- **No tocar el volumen `pgdata` actual ni la base de Salva.** Toda prueba desde cero se hace con
  otro nombre de proyecto de Compose (`docker compose -p s15check …`), con sus propios volúmenes,
  que se borran al terminar. Borrar o recrear `pgdata` es una operación irreversible: requiere a
  Salva.
- `corpus/` sigue congelado. Leer sus artefactos derivados está permitido.
- **No llamar a ningún proveedor de embeddings ni de LLM para poblar la base.** Si la ingesta
  actual no puede cargar los embeddings ya calculados sin volver a pedirlos, se para y se reporta
  el porqué.
- Sin auth, sin rate limiting y sin despliegue en cloud.
- El flujo de desarrollo de Salva no cambia: `docker compose up` sigue levantando dev con recarga.

## Decisiones

| # | Decisión | Porqué |
|---|---|---|
| D1 | **Puertos en loopback:** API `127.0.0.1:8000:8000` y front `127.0.0.1:8501:8501`, igual que la base | La API custodia la clave y hoy es alcanzable sin auth desde la red local. Salva solo usa el portátil. Los arneses siguen llegando por `localhost` |
| D2 | **La forma de producción va en `docker-compose.yml`, y la de desarrollo en `docker-compose.override.yml`.** El fichero base: sin bind mounts de código, sin `--reload`, `APP_ENV=production` y `FRONTEND_ENV=production`. El override (que Compose carga solo con `docker compose up`) añade los mounts, `--reload`, `APP_ENV=development` y `FRONTEND_ENV=development`. Producción se levanta con `docker compose -f docker-compose.yml up` | Hoy la forma de producción vive en un comentario. Con esta separación, dev sigue siendo el comando por defecto y producción no exige «acordarse de quitar cosas». Un override de producción no serviría, porque los volúmenes se fusionan en lugar de reemplazarse |
| D3 | **Servicio de inicialización de una sola ejecución (`init`)** con la misma imagen de la API: `alembic upgrade head` y después la ingesta desde los artefactos derivados versionados (chunks y embeddings ya calculados), montados en solo lectura. **Idempotente:** si la base ya está en la huella del corpus, no hace nada. La API hace `depends_on: init` con `condition: service_completed_successfully`. La imagen gana `migrations/` y `alembic.ini` si los necesita | En una máquina limpia, hoy la base queda vacía. La base vectorial es un dato **derivado**: se reconstruye de forma determinista, sin tokens. Que la API espere a `init` no contradice «degradar, no bloquear»: servir sobre una base a medio poblar es peor que no arrancar |
| D4 | **Fijar la versión de `uv`** en el `COPY --from=ghcr.io/astral-sh/uv:<versión>` del Dockerfile, con la que usa hoy el `uv.lock`. La base `python:3.11-slim` se queda flotando en el parche | `latest` en la herramienta que instala todo lo demás rompe la reproducibilidad. El parche de la base trae correcciones de seguridad |
| D5 | **Mínimo privilegio en la base.** Un rol propietario (el actual, que usan las migraciones y la ingesta) y un rol de aplicación **no superusuario** para la API, con `SELECT` en las tablas del corpus y solo lo que necesite en `feedback` (`INSERT` y `SELECT`, más las secuencias). En producción, las contraseñas llegan por entorno (`.env`, con su nombre en `.env.example`) y no van como literales en el fichero base. Dev puede conservar los valores por defecto en el override. El mecanismo (script de init de Postgres o el paso `init`) lo elige CC: el más simple que funcione en un volumen nuevo y en el actual | Hoy la API conecta como superusuario con la contraseña por defecto (anclado desde S14 para M6) |
| D6 | **Salud en dos endpoints.** `/health/live`: el proceso responde y no comprueba dependencias. `/health/ready`: `SELECT 1` contra la base con un timeout corto. **Ninguno llama al LLM ni a los embeddings.** `/health` se queda como alias de `live`. El healthcheck de Compose de la API usa `ready`. El front gana healthcheck sobre `/_stcore/health` | El liveness no debe depender de la base, o un corte de Postgres reiniciaría la instancia en cascada. El readiness sí. Antes de tocarlo, anotar en `decisions` qué comprueba hoy `/health` |
| D7 | **Comprobar la frontera, sin cambiar nada salvo que falle.** Con Playwright sobre el front en producción, registrar cada petición del navegador: todas deben ir al origen del front (`8501`) y ninguna a `8000`. Comprobar también que ninguna de las dos imágenes contiene `.env` ni secretos (listado del sistema de ficheros de la imagen y `docker history`) | La frontera solo es real si el navegador nunca habla con la API. Los Custom Components v2 son el punto de riesgo. Si alguno llama a la API desde el navegador, **se para y se reporta**: no se arregla en este brief |

## Medida y UAT (por CC)

Escribir en `S15-uat-1.md` cada comprobación con su salida:

1. **Desde cero** (`-p s15check`, forma de producción): `up` → `init` termina con éxito → API
   `healthy` → `/health/ready` 200 → `/api/v1/search` con una pregunta del golden set devuelve
   resultados. Anotar la duración de `init` y el número de chunks cargados, que debe coincidir con
   el de la base actual.
2. **Idempotencia:** un segundo `up` del mismo proyecto no recarga nada.
3. **Loopback:** los puertos publicados están en `127.0.0.1` (salida de `docker compose ps` o
   `netstat`).
4. **Readiness:** con la base parada, `/health/live` responde 200 y `/health/ready` no.
5. **Privilegio:** con el rol de la aplicación, un `DELETE` o `DROP` sobre las tablas del corpus
   falla, y un feedback por API se guarda.
6. **Frontera (D7):** lista de orígenes contactados por el navegador y el resultado de buscar
   `.env` y secretos en las imágenes.
7. **Dev intacto:** `docker compose up` en el proyecto de Salva sigue recargando al tocar `app/`, y
   sus datos siguen ahí.
8. **Captura** del front en producción (claro, 1440 px) respondiendo un ejemplo del catálogo.

Al acabar, `docker compose -p s15check down -v`.

Si una comprobación falla y no se arregla dentro del alcance de su decisión, **CC no itera**:
reporta el porqué y para.

## Entregables

- `S15-decisions-1.md` (log crudo con la etiqueta agnóstico o dominio) y `S15-uat-1.md`, en
  `RAG-Guide/sessions/S15 - Puesta en produccion/`.
- `ARCHITECTURE.md`: §3 salud, §6 (stack, variables nuevas, cómo levantar producción) y §7 (quitar
  lo resuelto). `CLAUDE.md` con el comando de producción. Entrada en `CHANGELOG.md`.
- `.env.example` con las variables nuevas.
- **Un commit** en `s15-llmops`.

## Qué NO hacer

- No borrar ni recrear `pgdata`, ni ejecutar `down -v` sobre el proyecto de Salva.
- No añadir runbook, CI ni smoke test: son los briefs 2 y 3.
- No tocar timeouts ni reintentos (brief 4).
- No mover las sesiones a Postgres: queda aplazado con disparador (resumen §8).
