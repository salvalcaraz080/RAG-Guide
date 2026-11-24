# S15 — Decisiones del brief 4: deadline de extremo a extremo

> **Hecho:** D1–D7 y la regla de `scripts/` del veredicto del brief 3. Commit en local sobre
> `s15-llmops`, **sin push** hasta diciembre.
>
> **Coste real ≈ 0,004 USD:**
> - el smoke: 0,0020 USD;
> - una consulta cortada a los 5 s: el intento cancelado no devuelve coste, pero no pasa del de una
>   respuesta completa.
>
> **Puerta de D3 superada:** 603 intentos medidos, p99 de 36,6 s, por debajo de 50 s.
>
> **La clave del catálogo no cambia** (`cc22cc5ed0afcc6c`, antes y después).

Etiquetas: **[agnóstico]** vale para cualquier sistema LLM servido; **[dominio]** es propio de
RAG-ECSS.

---

## 0. Timeouts efectivos antes del brief — [agnóstico]

Leídos del código instalado (LiteLLM 1.106.0, `openai` 2.41.0), sin cambiar nada:

| Capa | Configuración | Timeout efectivo | Reintentos |
|---|---|---|---|
| Router de LiteLLM | `Router(...)` sin `timeout` | **6.000 s** por llamada: `self.timeout = timeout or litellm.request_timeout`, y `litellm.request_timeout = 6000.0` | Timeout 2, rate limit 2, 5xx 1, autenticación 0, más el fallback |
| SDK de OpenAI, embeddings | `AsyncOpenAI(api_key=...)` | **600 s** de lectura, 5 s de conexión (`openai.DEFAULT_TIMEOUT`) | 2 (`DEFAULT_MAX_RETRIES`) |
| SDK de OpenAI, moderación | `AsyncOpenAI(api_key=...)` | 600 s / 5 s | 2 |
| Front | `QUERY_TIMEOUT_SECONDS = 120` | 120 s | — |
| Servidor | — | **ninguno** | — |

**Conclusión:** una petición podía seguir viva, y gastando, mucho después de que el front mostrara
«did not answer in time». Era el escenario del brief.

## 1. Puerta de D3 — duración por intento — [agnóstico]

**Fuentes:** los `llm_attempts` que guardan las ejecuciones del arnés de generación (las únicas con
el desglose; los registros de UAT y los logs no guardan intentos).

| Ejecución | Intentos | Máximo (s) |
|---|---|---|
| `generation_20261023-191136` | 84 | 36,6 |
| `generation_20261024-140241` | 84 | 30,9 |
| `generation_20261102-111935` | 174 | 38,4 |
| `generation_20261105-134017` | 174 | 47,0 |
| `generation_20261121-214736` | 87 | 36,7 |

- Todas con `claude-haiku-5-5`, 0 fallback y todos los intentos `valid`. Las ejecuciones anteriores
  al 23-10 no guardan intentos.
- **Distribución:** n = **603**, mediana 16,5 s, p95 28,3 s, **p99 36,6 s**, máximo 47,0 s.
- Los diez más lentos: 33,3; 33,3; 36,2; 36,6; 36,7; 36,9; 38,1; 38,4; 42,7 y 47,0 s.
- **La puerta pasa:** n ≥ 30 y p99 < 50 s. Se fija `LLM_ATTEMPT_TIMEOUT_SECONDS = 60`, con 13 s de
  margen sobre el máximo.
- **Matiz:** no hay intentos del fallback medidos. Con 60 s, `gpt-6-luna` hereda un tope calibrado
  con el primario.

## 2. D1 — Deadline por petición — [agnóstico]

- **Un objeto, `asyncio.timeout(None)`**, abierto en `answer_query`.
  - `_prepare` lo reprograma a `REQUEST_DEADLINE_SECONDS` **justo después de los guardrails**, así
    que la moderación queda fuera del presupuesto, como pide el brief (hay un test).
  - Cubre el historial, el retrieval (que el proveedor de contexto cronometra), el prompt, cada
    intento, la validación y la composición.
- **Al expirar:**
  - `asyncio.timeout` convierte su propia cancelación en `TimeoutError`. `answer_query` lo
    distingue de cualquier otro `TimeoutError` con `deadline.expired()` y lanza `DeadlineExceeded`;
    el router responde **504**, con `detail = "deadline_exceeded: …"`.
  - El intento en curso recibe `CancelledError`: se registra como `LLMAttempt(outcome="cancelled")`
    y `llm_call_failed` con `error_type: CancelledError`, `cancelled: true` y `cost_usd: null`, y se
    relanza.
  - `query_stages` sale con `outcome = DeadlineExceeded` y las etapas hasta el corte.
- **«El proveedor deja de generar»:** la cancelación cierra la petición HTTP en curso. Desde aquí no
  se puede ver el lado del proveedor; lo que sí se ve es que no hay `llm_call_completed` y que el
  intento termina en el instante del corte (UAT §2).
- **Lo que no cambia:**
  - la respuesta servida, porque el deadline no aparece en el contrato;
  - el catálogo, porque `serve` va antes de `answer_query`;
  - el arnés, que llama a `answer_query` y queda acotado igual.

## 3. D2 — Timeout del front derivado — [agnóstico]

- **Front:** `frontend/config.py` lee `REQUEST_DEADLINE_SECONDS` (por defecto 120) y expone
  `query_timeout_seconds = deadline + CLIENT_MARGIN_SECONDS (15)`.
  - `query()` exige ya el `timeout`, y desaparece `QUERY_TIMEOUT_SECONDS`: no quedan dos valores que
    puedan divergir.
  - `streamlit_app` le pasa el derivado.
- **Compose:** la API la recibe por `env_file`. El front, en su bloque `environment`, como
  `${REQUEST_DEADLINE_SECONDS:-120}`, interpolada del mismo `.env`. Es la excepción a «las del
  frontend viven solo en su `environment`»: esta es compartida y nace en `.env`.
- **Mensaje del 504:** el del brief, con referencia.

## 4. D3 y D4 — Intento acotado, sin reintento por timeout — [agnóstico]

- `Router(timeout=LLM_ATTEMPT_TIMEOUT_SECONDS)` y `RetryPolicy(TimeoutErrorRetries=0)`. Rate limit
  (2), 5xx (1), autenticación (0) y el fallback, sin cambios.
- **Test con LiteLLM real**, sin red: `mock_timeout` en el primario y `mock_response` en el
  fallback.
  - Cuenta las llamadas a `litellm.acompletion`: `["anthropic", "openai"]`, una de cada.
  - **Comprobado que discrimina:** con `TimeoutErrorRetries=2` el mismo test da `anthropic` tres
    veces y falla.

## 5. D5 — Reintento por esquema solo si cabe — [agnóstico]

- Antes del segundo intento, `_schema_retry_fits(deadline)` compara el tiempo que queda con
  `LLM_ATTEMPT_TIMEOUT_SECONDS`.
- **Si no cabe:** registra `schema_retry_skipped_no_budget` (`seconds_left`, `attempt_timeout_s`) y
  la petición acaba con `InvalidStructuredOutput` (502), lo mismo que cuando el reintento falla.
- Hay dos tests: el reintento que no cabe se salta, con una sola llamada y el evento registrado; el
  que cabe sigue ocurriendo.
- **Efecto con los defaults:** si el primer intento consume más de 60 s, ya no hay reintento por
  esquema. Hoy el p99 de un intento es de 37 s, así que en la práctica no cambia nada medido.

## 6. D6 — Timeouts de OpenAI — [agnóstico]

- **Constante `OPENAI_REQUEST_TIMEOUT_SECONDS = 10.0`** en `app/config.py`, que es su único sitio.
  - **Moderación:** `AsyncOpenAI(..., timeout=10, max_retries=2)`. El cliente solo sirve peticiones.
  - **Embeddings:** **por llamada**, no en el cliente. El mismo cliente singleton lo usa
    `corpus/embed_all.py` con lotes de 128 textos, y un tope de 10 s pensado para una consulta
    podría cortar un lote. `embed_texts` acepta `timeout=` y solo `embed_query` lo pasa. Los siete
    clientes falsos de los tests aceptan ahora ese argumento.
- **Peor caso por etapa:** 3 × 10 s = 30 s más las esperas entre reintentos. Bastante por debajo del
  deadline, y el deadline también lo acota.

## 7. Regla de `scripts/` — [dominio]

Reescrita en `CLAUDE.md`, tal como pidió el chat:
- **CLIs de operación que se mantienen:** `smoke`, `catalog`, `feedback`.
- **Scripts de una sesión, con prefijo**, que no se mantienen.

Se quita la marca de excepción del smoke.

## 8. Documentación

- **`ARCHITECTURE.md`:**
  - §3: subsección nueva «Presupuestos de tiempo de `/query`», con la tabla deadline → intento →
    llamada a OpenAI, el reintento que no cabe, el porqué de los valores y lo que había antes;
  - §3: `cancelled` en los `outcome` de `query_stages`;
  - §4: el timeout del front derivado y el 504 en la tabla de mensajes;
  - §6: las dos variables;
  - §7: **fuera «Capas de reintento sin decidir»**. No queda nada abierto de esa deuda que pida una
    línea, salvo el matiz de §1 sobre el fallback, que no tiene medida propia.
- **`RUNBOOK.md` §14:** el 504, cómo leer `DeadlineExceeded` y por qué el deadline no se toca como
  reparación.
- **`CLAUDE.md`:** el 504 en el servicio, el timeout del front, las variables, la regla de
  `scripts/` y la decisión pendiente cerrada.

## 9. Lo que queda, con su motivo

| Pendiente | Motivo |
|---|---|
| Push | Sin minutos de Actions hasta diciembre (brief 2b) |
| Duración de intento del fallback | Sin medida: 0 fallbacks en 603 intentos. Hereda los 60 s |
| `Select-String DeadlineExceeded` (runbook §14) sobre el stack de producción | Se ejecutó la búsqueda por referencia, que encuentra la misma línea; la genérica no tenía en qué buscar tras recrear el contenedor |
| Coste del intento cancelado | No se puede conocer desde el cliente; queda `null` |
