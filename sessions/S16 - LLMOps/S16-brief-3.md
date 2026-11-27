# S16 — Brief 3: informe operativo y tope diario de coste

> Rama `s16-llmops`, después del brief 2. Sin push.
> **Coste real 0:** el informe lee `request_log`; el tope se prueba con filas sembradas y un límite
> artificialmente bajo en `-p s16check`.
> **Contexto:** `S16-resumen.md` §4, §5 y §9 (H3, H4).

## Objetivo

Responder a «¿sigue siendo bueno?» y «¿cuánto cuesta?» sobre el tráfico real, con un comando. Y que
un bucle o un abuso no pueda gastar más de un tope diario.

## Decisiones

| # | Decisión | Porqué |
|---|---|---|
| D1 | **`scripts/ops_report.py --since <periodo>`** (por defecto 7 días) lee `request_log` y escribe un informe en markdown en `data/ops/` (sin commitear) y en la salida estándar. **Agrupado por identidad de salida**: si cambió dentro del periodo, cada identidad tiene su bloque | Con nuestro volumen, un informe periódico; un número que mezcla dos configuraciones no significa nada |
| D2 | **Contenido**, en este orden: volumen (en vivo, catálogo, error, evaluación); **distribución de estados** y tasa de abstención (`out_of_domain`, `out_of_material`, `partial`); huecos por tipo; degradaciones; **KPI de alucinación antes del guardrail** (citas no `verified`, retiradas, `invalid_ref`, `needs_review` y reintentos por esquema, por respuesta en vivo); **tasa de fallback**; errores por tipo; coste total, por día y por respuesta en vivo (mediana); latencia p50 y p95. **Cada percentil lleva su N**, y con N < 20 se marca como no significativo | Son los KPIs del art. 4 en la forma de nuestro sistema; el N evita leer ruido como señal |
| D3 | **Avisos al principio del informe**, solo con reglas sencillas: cualquier fallback; cualquier 5xx; un KPI de alucinación > 0; coste del día por encima del 50 % del tope; un cambio de identidad dentro del periodo; feedback «Poor» nuevo (contado desde `feedback`) | Que el informe se lea en diez segundos |
| D4 | **Tope diario de coste: `DAILY_COST_LIMIT_USD`** (por defecto 2,00). Antes de recuperar contexto, `/query` suma el `cost_usd` de hoy (UTC) en `request_log`; si ya alcanza el tope, responde **503 tipado** (`budget_exhausted`) sin llamar al proveedor. El catálogo se sigue sirviendo (no gasta). El front muestra un mensaje propio con la referencia | Es la barrera de coste inmediata; con ~0,003 USD por respuesta, 2 USD son unas 600 respuestas al día |
| D5 | **Si la suma falla, el tope no se puede comprobar y la petición sigue** (y se registra `cost_cap_unchecked`). La base caída ya hará fallar el retrieval por su cuenta | El tope es una red, no una dependencia nueva del camino de la respuesta |
| D6 | **La API necesita leer su propio coste:** se concede `SELECT` sobre las columnas `created_at` y `cost_usd` de `request_log` (o una vista con la suma), no sobre el contenido | Mínimo privilegio: la API lee lo justo para el tope |
| D7 | **Límite de gasto en las consolas de Anthropic y OpenAI: acción de Salva.** El brief lo deja en `RUNBOOK.md` (dónde, qué valor sugerido, por qué va antes que el tope propio) | Funciona aunque el sistema esté caído o mal instrumentado. CC no tiene acceso a las consolas |

## UAT (por CC)

En `-p s16check`:

1. **Informe** sobre filas reales de los briefs 1 y 2 más filas sembradas que cubran cada aviso de
   D3; el informe completo en el UAT.
2. **Tope:** con `DAILY_COST_LIMIT_USD=0.000001` y una fila sembrada, `/query` da 503
   `budget_exhausted` sin `llm_call_started`; una pregunta del catálogo se sirve. Captura del mensaje
   del front (claro, 1440 px).
3. **Suma rota** (vista revocada): la petición sigue y aparece `cost_cap_unchecked`. Sin coste: se
   comprueba con el proveedor mockeado o hasta el punto en que se decide.
4. Privilegio: con la credencial de la API, la pregunta y el payload de `request_log` no se pueden
   leer.

Si una comprobación falla y no se arregla dentro del alcance de su decisión, **CC no itera**:
reporta y para.

## Entregables

- `S16-decisions-3.md` y `S16-uat-3.md`.
- `scripts/ops_report.py`, el tope en `/query`, su mensaje en `frontend/errors.py`, `.env.example`.
- `ARCHITECTURE.md` §3 (tope y su código de error en el contrato) y §6, `RUNBOOK.md` (leer el
  informe, el tope agotado, los límites de consola), `CHANGELOG.md`.
- **Un commit** en `s16-llmops`.

## Qué NO hacer

- No añadir Prometheus, Grafana ni alertas por correo o mensajería.
- No meter el informe en CI.
- No tocar el arnés ni el golden set (briefs 4 y 5).
