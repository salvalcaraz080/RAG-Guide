# S15 — Decisiones del brief 3: operabilidad

> **Hecho:** D1–D7. Commit en local sobre `s15-llmops`, **sin push** hasta diciembre. **Coste
> real: ≈ 0,0023 USD**, una sola `/query` del smoke, que pasó a la primera, así que no hubo
> repetición. Los fallos inducidos no llegaron a generar: el 502 falla en la autenticación y el
> 503 antes del modelo. Solo gastan una moderación (gratis) y un embedding (≈ 0).
>
> **Hallazgos:**
> - Con la contraseña del rol incorrecta, `/health/ready` daba **500**, no 503, y la etapa de base
>   de `/query` daba 500, no 503. Arreglado: §6.
> - `up --wait` de solo `init` informa «Healthy» aunque `init` falle. Está anotado en el runbook.

Etiquetas: **[agnóstico]** vale para cualquier sistema LLM servido; **[dominio]** es propio de
RAG-ECSS.

---

## 1. D1–D2 — `RUNBOOK.md` — [agnóstico]

- En la raíz y en español. Al principio, los prerrequisitos y las dos formas (§0); después,
  **14 secciones**, una por síntoma.
- **Formato:** qué mirar → causa probable → acción → qué esperar. Comandos en **PowerShell**,
  porque es la máquina de operación de Salva, y en la forma de producción. En dev se quita
  `-f docker-compose.yml`.
- Sin porqués: cuando hacen falta, enlaza a `ARCHITECTURE.md`. Los dos síntomas esperados (7 y 8)
  enlazan a §7.
- **Síntomas:** los 12 del brief, más 2 que añadí.
  - **§13, Docker no responde.** Incidencia del brief 1: el motor devolvía 500.
  - **§14, «The service did not answer in time».** Es el mensaje nuevo de D5 para el timeout del
    front. Necesita una entrada propia porque la API puede seguir trabajando cuando el front ya se
    ha rendido.
- **La referencia, en dos sitios** (§12): en el log de la API con todo, y en el del front con hora
  (`-t`). El del front es el único que tiene algo cuando la API no respondió.

Resultado de ejecutar cada comando en `S15-uat-3.md` §1.

## 2. D3 — Cada comando, ejecutado — [agnóstico]

Contra `-p s15check` en forma de producción. Lo destructivo y las claves falsas, ahí o en un segundo
proyecto mío (`-p s15port`). Lo que ejecutarlo cambió en el runbook:

- **§6, `docker compose ls` → `ls -a`.** Al reproducir el conflicto de puertos, el proyecto que
  falló queda en `created(4)` y `ls` sin `-a` **no lo lista**. El primer comando del síntoma no
  habría encontrado al culpable.
- **§5, no fiarse de `up --wait` para `init`.** Con `init` fallando (`guard_refused`), `up -d --wait
  init` informó «Healthy» y salió con 0, porque `init` no tiene healthcheck. El runbook manda mirar
  `ps -a init`, que sí da `Exited (1)`.
- **§5, mensajes de `guard_refused`.** Copiados del código: `embeddings.json is missing: mount
  data/processed/`, y los de incoherencia de los artefactos.
- **§11, el porqué de recrear `init` y `api` juntos.** Lo comprobé recreando solo `api` con la
  contraseña nueva, y sale 503. Antes del arreglo de §6 salía 500.

**Cómo induje los fallos sin tocar `.env` ni el repo:**
- clave falsa: un override en el scratchpad con `environment:`, que gana a `env_file`;
- `init` sin artefactos: otro override que monta una carpeta vacía en `/app/data/processed`;
- contraseña rotada: `$env:APP_DB_PASSWORD`, porque la variable de la shell gana a `.env` en la
  interpolación.

Después de cada inducción, la configuración real se restauró y se comprobó con `/health/ready`.

## 3. D4 — `X-Request-ID` de punta a punta — [agnóstico]

**Diseño:** la referencia **nace en el front**, no en la API.

**Por qué:** la UAT pide referencia también con la API parada. Si la generara la API, ese caso no
tendría ninguna, y es justo el caso en que el usuario más la necesita.

**Cómo:**
- `backend_client` manda un `uuid4` nuevo en `X-Request-ID` en cada petición.
- La API lo **adopta si es un UUID** (`request_id_from`). Si no lo es, genera uno nuevo, así que
  ningún texto del cliente llega al log; los casos de inyección están cubiertos en los tests.
- El middleware pone la cabecera en **todas** las respuestas.
- Una excepción sin handler se registra (`unhandled_exception`, tipo y mensaje) y se responde allí
  como 500 con cabecera. Sin esto, el 500 de Starlette saldría sin referencia.
- En el front, la referencia es el eco de la API o, si no lo hay, el id enviado. Cada fallo se
  registra en su log (`backend_request_failed`).

**Lo que es decisión, por si el chat la quiere de otra forma:** aceptar el id del cliente. La
alternativa, que solo la API lo genere, deja sin referencia el fallo de conexión.

**Detalle:** la línea del front sale sin hora, porque es el `logging` estándar sin formato. El
runbook usa `logs -t`, que la añade Docker.

## 4. D5 — Mensajes por tipo — [agnóstico]

| Fallo | Mensaje |
|---|---|
| 502 | The language model provider did not respond. Please try again in a moment. |
| 503 | Searching the standards is not available right now. Please try again later. |
| 500 | Something went wrong inside the service. |
| Otro 5xx | The service failed (HTTP n). |
| Sin conexión | The service cannot be reached right now. Please try again later. |
| Timeout | The service did not answer in time. Please try again in a moment. |

- Todos llevan `Reference: <8>` en su propia línea.
- **El 422 de la pregunta conserva su mensaje y va sin referencia.** Es suyo arreglarlo, y la
  referencia sería ruido. Los demás 4xx (400 del guardrail y 422 no mapeados) sí llevan referencia.
- **Un 5xx ya no muestra el `detail` del backend**, por ejemplo «retrieval is unavailable». Es
  técnico y el usuario no puede hacer nada con él; está en el log.
- **La URL del backend** (`http://api:8000`) tampoco aparece en el mensaje; va al log del front.
- Timeout y sin conexión se separan, porque en un timeout la petición puede seguir viva en la API.

## 5. D6 — `scripts/smoke.py` — [agnóstico]

- **Pregunta fija:** «What does ECSS-E-ST-40C require for software unit testing?».
  - No está en el catálogo ni en el golden set.
  - Si `/examples` la ofrece, el script aborta antes de consultar. Compara sin mayúsculas ni
    espacios.
  - **Además, un test de contrato** comprueba que no está en **ninguna** entrada de `catalog.json`.
    `/examples` solo lista las ofrecidas (11 de 13 aprobadas), y una aprobada no ofrecida también
    se serviría sin modelo.
- **Aserciones:**
  - `served_from = live`;
  - `cost_usd` > 0;
  - `status` dentro del enum, leído de `app.schemas.query.Status`, no copiado;
  - al menos una cita `verified`;
  - ninguna degradación de error.
- **«Degradación de error» la definí yo:** `moderation_unavailable` y `table_labels_unavailable`.
  Son una dependencia o la puesta en marcha rotas. El resto son topes que hacen su trabajo, y
  `routing_filter_empty` depende de la pregunta.
- Se para en la primera comprobación que deja sin sentido las demás. Salida: una línea por
  comprobación, la referencia de `/query` y código 0 o 1. Usa `httpx` con `transport` inyectable
  para los tests.
- **Ubicación:** `scripts/`, como dice el brief. Pero `CLAUDE.md` define `scripts/` como
  exploración que no se re-ejecuta, y el smoke se re-ejecuta en cada despliegue. Lo anoté como
  excepción en `CLAUDE.md`. Si el chat prefiere otro sitio (por ejemplo, `app/ops/` o un
  `ops/smoke.py`), es mover un fichero.

## 6. Arreglo: un rechazo de conexión de la base daba 500 — [agnóstico]

- **Qué pasaba:** con la contraseña de `rag_ecss_app` incorrecta, `/health/ready` respondía
  **500**. Así que la sonda tiraba la API por error, no por «no lista».
- **Causa:** `asyncpg` lanza `InvalidPasswordError` (un `PostgresError`) al conectar, y SQLAlchemy
  no la envuelve, así que no es ni `SQLAlchemyError` ni `OSError`.
- **El mismo hueco en `/query`:** la etapa `database` del proveedor de contexto la dejaba escapar
  como 500 («Something went wrong»), en vez del 503 de búsqueda no disponible.
- **Arreglo:** las dos capturan también `asyncpg.exceptions.PostgresError`, con un test por caso.
  Reconstruido y medido: 503 con `readiness_failed`, `password authentication failed for user
  "rag_ecss_app"`.
- **Alcance:** está dentro de D3, porque es lo que el runbook §11 promete. Es código del brief 1 y
  de antes; va en **Fixed** del CHANGELOG.

**Detalle relacionado:** `unhandled_exception` usaba `log.exception`. Sin un procesador que formatee
la traza, el JSON solo traía `"exc_info": true`. Ahora registra el tipo y el mensaje.

## 7. D7 — `COMMANDS.md` — [dominio]

- Fuera: Redis, `cache_hit` y `/health` como única sonda. Lo operativo enlaza al runbook y queda la
  sección de Compose en desarrollo.
- **`COMMANDS.md` está en `.gitignore`** («Archivo de uso personal — excluido de Git»). El cambio
  vive solo en la copia de Salva y no entra en el commit. Si el chat lo quiere versionado (el brief
  lo lista como entregable), es quitar una línea de `.gitignore`; es decisión de Salva.

## 8. Lo que queda, con su motivo

| Pendiente | Motivo |
|---|---|
| Push del commit | Brief 2b: sin minutos de Actions hasta diciembre |
| `llm_call_completed` en §9, sin líneas que mostrar | La única `/query` pagada fue la del smoke, y su contenedor se recreó después. El comando funciona: la misma búsqueda por referencia encontró `query_stages` y `llm_call_failed` |
| Reiniciar Docker Desktop (§13), no ejecutado | Habría tirado los dos stacks sin necesidad. `docker info` sí se ejecutó |
| Rotar una clave real (§10), no ejecutado | Toca claves reales. Lo hice con clave falsa (override) y con recreación de la API |
| Forma de dev (`docker compose up --build` / `down`), no ejecutada en este brief | Es el stack de Salva; se probó en el brief 1 (`S15-1-dev-intact`). Aquí solo `docker stop` / `start` de sus contenedores |
| Hora en el log del front | Lo da `logs -t`. Un formato propio en Streamlit es otro cambio |
