# S15 — Brief 4: deadline de extremo a extremo

> Rama `s15-llmops`, después del brief 3. **Sin push hasta diciembre.**
> **Coste real ≤ 0,02 USD:** una consulta real con el deadline forzado a pocos segundos y el smoke
> con el deadline por defecto.
> Contexto: `S15-resumen.md` §3 (matiz del timeout) y §7 (H8); `S14-decisions.md` §1.2 (inventario
> de capas de reintento); `ARCHITECTURE.md` §7, «Capas de reintento sin decidir», que este brief
> cierra.

## Antes de empezar: la regla de `scripts/` (veredicto del brief 3)

Actualizar `CLAUDE.md`. `scripts/` tiene dos tipos de contenido:
- CLIs de operación reutilizables (`smoke`, `catalog`, `feedback`), listados por nombre;
- scripts de una sesión, con prefijo de sesión (`s15_uat_*`, `pre_m6b_*`), que no se mantienen.

Quitar la marca de excepción del smoke. Va en el mismo commit que este brief.

## El problema

El front corta a los **120 s** (`QUERY_TIMEOUT_SECONDS`). El servidor no tiene ningún límite propio:
- el Router de LiteLLM no fija timeout por llamada, así que se queda en el default de la librería;
- los clientes de OpenAI de embeddings y moderación tampoco lo fijan;
- el peor caso inventariado es de 12 llamadas a proveedor.

Así que una petición puede seguir viva, y gastando tokens, mucho después de que el usuario haya
visto «The service did not answer in time». Es el escenario del art. 3 tal cual. Además, el
reintento por timeout del primario (2 veces) gasta el presupuesto en el mismo despliegue que ya
falló, cuando el fallback es mejor uso.

**Comprobar primero, sin cambiar nada:** el timeout efectivo de hoy en cada capa (Router, SDK de
embeddings y de moderación) leído del código instalado. Anotarlo en `decisions` §0.

## Decisiones

| # | Decisión | Porqué |
|---|---|---|
| D1 | **Un deadline por petición en el servidor, `REQUEST_DEADLINE_SECONDS`, default 120.** Envuelve todo el trabajo de `/query` posterior a los guardrails (retrieval, prompt, llamadas al modelo, validación y composición) en un `asyncio.timeout`. Al expirar: **504** tipado (`deadline_exceeded`), `query_stages` con `outcome=DeadlineExceeded` y las etapas hasta el corte, y `llm_call_failed`/`cancelled` del intento en curso. La cancelación de `asyncio` corta la petición HTTP al proveedor, que deja de generar. `cost_usd` del intento cortado es `None` (desconocido), nunca 0 | Un solo presupuesto acota todas las capas a la vez, sin decidir los reintentos uno por uno. 120 s es el valor que el front ya aceptaba: no cambia la experiencia y cierra el gasto huérfano. Calidad antes que latencia: no se baja |
| D2 | **El front deriva su timeout del mismo valor:** `REQUEST_DEADLINE_SECONDS + 15` s. La variable llega a los dos servicios desde `.env` en Compose (con su nombre en `.env.example`). El 504 tiene mensaje propio en D5 del brief 3 («The answer took too long to prepare. Please try again; a shorter or more specific question may help.»), con referencia | El cliente siempre espera un poco más que el servidor: el servidor corta primero y responde con un error tipado, en lugar de que el cliente se rinda a ciegas. El «timeout» del front queda solo para la API colgada o caída |
| D3 | **Timeout por intento del modelo, `LLM_ATTEMPT_TIMEOUT_SECONDS`, default 60**, en el Router. **Puerta preregistrada:** antes de fijarlo, medir la distribución de la duración por intento (`llm_attempts[].ms`) con los datos ya guardados (registros de UAT, ejecuciones del arnés de generación con latencias, logs disponibles). **Si el p99 supera los 50 s, o hay menos de 30 intentos medidos, CC no fija el valor: reporta la distribución y para** | Sin timeout por intento, un primario colgado se come todo el deadline y el fallback no llega a intentarse. 60 s está por encima del peor caso medido (44 s, agotando los 16.000 tokens), pero hay que comprobarlo con datos |
| D4 | **Sin reintento por timeout en el mismo despliegue:** `RetryPolicy` de timeout de 2 a **0**. Un timeout pasa directo al fallback. Las demás políticas (rate limit, 5xx) se quedan como están | Un despliegue que acaba de agotar 60 s es mal sitio para gastar otros 120. El fallback es otro proveedor |
| D5 | **El reintento por esquema solo empieza si queda presupuesto:** si el tiempo restante es menor que `LLM_ATTEMPT_TIMEOUT_SECONDS`, no se reintenta, y el resultado es el mismo que hoy cuando el reintento también falla. Se registra `schema_retry_skipped_no_budget` | Empezar un intento que el deadline cortará seguro es pagar tokens por nada |
| D6 | **Timeouts explícitos en los clientes de OpenAI** de embeddings y moderación: **10 s** por llamada, con sus 2 reintentos del SDK | Una llamada de embedding tarda menos de 1 s. Con el default de la librería, un proveedor colgado agotaría el deadline en la etapa `embedding` sin dejar rastro claro |
| D7 | **Documentación:** `ARCHITECTURE.md` §3 (tabla de presupuestos: deadline → intento → SDK), §6 (variables) y §7 (quitar «Capas de reintento sin decidir» y dejar en su lugar una línea con lo que sigue abierto, si queda algo). `RUNBOOK.md` §14 con el 504 y cómo encontrar `DeadlineExceeded` por referencia | Cierra la deuda inventariada en S14 |

## Medida y UAT (por CC)

1. **Puerta de D3:** la distribución de `llm_attempts[].ms` (n, mediana, p95, p99, máximo) y de qué
   fuentes sale.
2. **Mockeado (suite de contrato):**
   - un LLM falso que tarda más que el deadline → 504 en deadline + ε, con `query_stages` bien formado;
   - un timeout de intento → fallback, sin reintentar el primario;
   - un reintento por esquema que no cabe → se salta y se registra;
   - el front muestra el mensaje del 504 con referencia.
3. **Real, en `-p s15check`:** `REQUEST_DEADLINE_SECONDS=5` y una pregunta fuera del catálogo →
   504 en ~5 s; el log muestra el corte y la cancelación del intento; captura del front (claro,
   1440 px).
4. **Real, deadline por defecto:** el smoke en verde, para comprobar que el camino normal no cambia.
5. **Registros de UAT** de 3 como `pending`, que juzga el chat.

Si una guarda falla, **CC no itera**: reporta el porqué y para.

## Entregables

- `S15-decisions-4.md` y `S15-uat-4.md`.
- Los documentos de D7, `.env.example`, `CLAUDE.md` (regla de `scripts/` y variables nuevas) y una
  entrada en `CHANGELOG.md`.
- **Un commit** en `s15-llmops`, sin push.

## Qué NO hacer

- No bajar el deadline por debajo de 120 s ni optimizar latencia.
- No tocar el número de reintentos por rate limit o 5xx, ni el fallback.
- No añadir alertas de coste ni de latencia (S16).
- No tocar el prompt ni el retrieval. La huella de validez del catálogo no debe cambiar:
  comprobarlo. Si cambia porque incluye parámetros del Router, **no** se regenera el catálogo: se
  reporta y decide el chat.
