# S16 — Decisiones del brief 3: informe operativo y tope diario de coste

> **Hecho:** D1–D7. Un commit en `s16-llmops`, **sin push**.
>
> **Coste real: 0.** El informe lee filas; el tope se probó con un límite de 0,000001 USD y filas
> sembradas en `-p s16check`, sin llamar al modelo.
>
> **Decidido dentro de D4, para que el tope sea honesto:** una petición que acaba en error ya no
> guarda coste `NULL` cuando pagó intentos. Cada intento lleva su `cost_usd` y la fila suma los
> conocidos. Sin esto, un bucle de salidas inválidas o cortadas gastaría sin que el tope lo viera.
>
> **Para el chat:**
> - el texto del mensaje del front (D4);
> - los valores sugeridos para las consolas (D7);
> - que el tope no cubre el arnés ni `catalog generate` (D7).

Etiquetas: **[agnóstico]** vale para cualquier sistema LLM servido; **[dominio]** es propio de
RAG-ECSS.

---

## D1. `scripts/ops_report.py` — [agnóstico]

- `uv run python -m scripts.ops_report [--since 7d]` acepta días `Nd` u horas `Nh`; cualquier otra
  forma es un error de uso.
- Lee `request_log` y `feedback` con la credencial de propietario del `.env`. Escribe
  `data/ops/ops_report_<fecha UTC>.md` (`data/` no se commitea) y lo mismo en la salida estándar.
- **Un bloque por `output_key`**, ordenados por su primera fila. Una fila con clave desconocida va
  a su propio bloque, `unknown`.
- **Separación lógica/carga:** `render`, `alerts` e `identity_block` son puras sobre `LogRow`, una
  dataclass con las columnas que el informe lee, nunca la pregunta ni la respuesta. `load` es lo
  único que toca la base, así que la suite prueba el informe sin base (28 tests).

## D2. Contenido — [agnóstico]

En el orden del brief, por identidad:

- **Volumen:** en vivo, catálogo, error y evaluación.
- **Estados y abstención:** sobre las **respuestas en vivo**. El catálogo no se abstiene nunca y
  sus respuestas son fijas, así que mezclarlo diluiría la señal.
- **Huecos y degradaciones.**
- **Alucinación antes del guardrail:** citas no `verified`, por veredicto; refs retirados
  (`invalid_ref`); afirmaciones sin fuente; reasignaciones; `needs_review` y reintentos por
  esquema, sobre las respuestas en vivo.
- **Fallback y errores por tipo.**
- **Coste:** total, por día y mediana por respuesta en vivo.
- **Latencia:** p50 y p95.

Detalles de cálculo:

- **Percentiles por rango más cercano**, con su N. Por debajo de 20 se marcan «not significant».
  La mediana del coste también lleva su N.
- **Evaluación:** sus filas se cuentan en el volumen y quedan fuera de los KPIs. **El coste sí las
  incluye**, porque se pagan, y el informe lo dice.

## D3. Avisos — [agnóstico]

Seis reglas sobre el periodo entero, sin las filas de evaluación:

1. cualquier fallback;
2. cualquier 5xx, por código;
3. algún KPI de alucinación por encima de cero (cada veredicto queda en el bloque);
4. el coste de hoy (la misma vista que el tope) por encima del 50 % del tope;
5. más de una identidad en el periodo;
6. valoraciones «Poor» con `review_status = new` actualizadas dentro del periodo.

Sin ninguna, «None.».

**Los 503 del tope cuentan como 5xx.** Son peticiones rechazadas, y que salgan en el aviso es lo
que se quiere ver. «Errors by type» los separa (`BudgetExhausted (503)`).

## D4. Tope diario — [agnóstico]

- **Configuración:** `DAILY_COST_LIMIT_USD` (2,00, > 0) en `Settings`, `.env` y `.env.example`.
  Queda fuera de la clave del catálogo, porque no cambia la salida.
- **Dónde:** en el router, **después del catálogo y antes de `answer_query`**, es decir, antes
  incluso de los guardrails. «Antes de recuperar contexto» pide no gastar en nada, y
  `llm_service` no puede leer la base (no importa `db`). Un rechazo por tope no llama a ningún
  proveedor: ni moderación, ni embedding, ni modelo.
- **Respuesta:** `BudgetExhausted` → **503** con `detail` = `budget_exhausted: the service has
  reached its usage limit for today; try again tomorrow`. Es el mismo patrón de prefijo tipado que
  `deadline_exceeded`. En el log queda `budget_exhausted` (`spent_usd`, `limit_usd`), y en
  `request_log` una fila `BudgetExhausted`.
- **Front:** un 503 cuyo `detail` empieza por `budget_exhausted` muestra «The service has reached
  its usage limit for today. Please try again tomorrow.» con la referencia. **El texto es una
  propuesta; lo juzga el chat.**
- **El coste de los errores** (decidido aquí, ver la cabecera): `LLMAttempt` gana `cost_usd`, lo
  facturado por ese intento, y `None` si la llamada lanzó o se canceló.
  - La fila de un error suma los conocidos, o `NULL` si no hay ninguno.
  - El campo aparece también en `query_stages` y en los artefactos del arnés (un campo más; el
    arnés no se toca).
- **Límite conocido:** dos peticiones simultáneas bajo el tope pasan las dos, y el coste de una se
  conoce al terminar. El exceso posible es lo que cuestan las peticiones en vuelo al cruzar el
  tope.

## D5. Si la suma falla, la petición sigue — [agnóstico]

- **Qué cuenta como fallo:** cualquier excepción al leer la vista, o más de 2 s
  (`READ_TIMEOUT_SECONDS`).
- **Qué pasa:** se registra `cost_cap_unchecked` (tipo, error del driver sin la sentencia, límite)
  y se sigue.
- **Comprobado en la UAT:** con la vista revocada, la petición pasó el tope y siguió hasta el
  retrieval.

## D6. La API lee lo justo — [agnóstico]

- **La vista:** `request_log_cost_today` (migración `0008`) es la suma de `cost_usd` desde
  medianoche UTC.
- **El permiso:** la API tiene `SELECT` sobre la vista y nada sobre la tabla salvo `INSERT`. Una
  vista se ejecuta con los permisos de su propietario, así que la API obtiene la suma sin poder
  leer ninguna fila.
- **Por qué una vista y no `SELECT` por columna:**
  - **Un solo dato:** la vista expone solo la suma, no fechas ni costes fila a fila.
  - **Revocación exacta:** `init` revoca con `REVOKE ALL ON ALL TABLES` (que cubre las vistas) y
    luego concede. Los privilegios por columna no los quita ese `REVOKE`, y el resultado dejaría
    de ser exacto.
- **Cómo lo aplica `init`:** `bootstrap.READABLE_VIEWS` y `grant_statements(..., views)`.

## D7. Límites de consola: acción de Salva — [agnóstico]

- **Dónde está:** RUNBOOK §18 tiene dónde, el valor sugerido y por qué va antes que el tope propio.
- **Lo que solo cubre la consola** (además de la razón del brief, que funciona con el sistema
  caído):
  - el arnés y `scripts/catalog.py generate`, que llaman a `answer_query` sin pasar por el router;
  - una clave filtrada.
- **Valores sugeridos**, orientativos:
  - **Anthropic:** 50 USD/mes con aviso al 50 %.
  - **OpenAI:** 20 USD/mes.
- **Ruta de menú:** la doy como «Settings → Limits», con el aviso de que las consolas cambian. CC
  no tiene acceso a ellas y no la ha verificado.

## Qué queda abierto

- **Acción de Salva:** configurar los límites de las dos consolas (RUNBOOK §18).
- **Tu stack de desarrollo** necesita `init` para tener `0007` y `0008`. Sin `0008`, el tope
  registra `cost_cap_unchecked` y deja pasar cada pregunta.
- **Texto del mensaje del front** y **valores de consola**: juicio del chat.
