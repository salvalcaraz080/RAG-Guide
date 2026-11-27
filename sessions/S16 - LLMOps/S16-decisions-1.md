# S16 — Decisiones del brief 1: modelos fijados a snapshot

> **Hecho:** precondición (`S15-closing`, `5c4bb37` en `s15-llmops`) y D1–D5. Un commit en local
> sobre `s16-llmops`, **sin push** hasta diciembre.
>
> **Coste real ≈ 0:** dos llamadas mínimas a OpenAI (13 tokens cada una), menos de 0,0001 USD. El
> resto son listados de modelos, que no consumen tokens.
>
> **Resultado:** los dos nombres **ya eran snapshots, sin fecha**. No cambia ningún nombre, así que
> la clave del catálogo sigue siendo `cc22cc5ed0afcc6c` y `rekey` (D3) no se implementa.
>
> **Desviación decidida con Salva:** D4 no puede exigir «forma de snapshot fechado», porque
> avisaría en cada arranque con la configuración correcta. Cuenta como fijado lo que lleva fecha
> **o** está en una lista de snapshots sin fecha verificados (§D4).

Etiquetas: **[agnóstico]** vale para cualquier sistema LLM servido; **[dominio]** es propio de
RAG-ECSS.

---

## Precondición: `S15-closing` — [dominio]

Un commit en `s15-llmops`, con la suite en verde (2.004), y desde él la rama `s16-llmops`.

- **Tooltip de «Partial answer»:** «What the indexed standards do not cover is listed under the
  answer» pasa a «The parts the search did not bring back are listed under the answer», con la
  cadena del veredicto de `S15-uat-5.md`.
- **Frase de lo normativo** (About): «**Normative** text states what is required, such as
  requirements; whether it binds your project depends on your contract (see below).», también con
  la cadena del veredicto. «Informative» empieza frase nueva.
- **Registros:** los 9 `pending` de los briefs 3, 4 y 5 pasan a `ok`, `judge = chat`, con la razón
  de cada comprobación de su `S15-uat-N.md`.

**Visto y no tocado:** el tooltip de la autoridad `normative` en el panel de fuentes
(`frontend/presentation.py`, `AUTHORITY_TIPS`) dice «binding text of a standard». Tiene el mismo
problema que la frase corregida, pero el veredicto no lo nombraba. Queda para el chat.

## D1. A qué snapshot resuelve cada nombre — [agnóstico]

**La prueba necesita un control.** Que un proveedor devuelva el mismo nombre que se le pidió no
demuestra nada si ese proveedor nunca devuelve otro. Por eso cada nombre se comparó con un alias
conocido del mismo proveedor, que sí se resuelve a un nombre fechado.

| Nombre | Control: alias → resuelto | El nombre configurado devuelve | Fuente (orden del brief) |
|---|---|---|---|
| `claude-haiku-5-5` | `GET /v1/models/claude-haiku-4-5` → `claude-haiku-4-5-20251001` | `claude-haiku-5-5` en el Models API; y `model` = `claude-haiku-5-5` en **1.564** respuestas guardadas (960 `model`, 604 `model_used`), que LiteLLM toma de `completion_response["model"]` | (a) y (b) |
| `gpt-6-luna` | una respuesta a `gpt-5.4-nano` trae `model` = `gpt-5.4-nano-2026-03-17` | `gpt-6-luna` en la respuesta; `/v1/models` no tiene ninguna variante fechada de ningún `gpt-6*` | (b) no basta (ver abajo); (c) |

- **Por qué (a) no bastaba para Anthropic sola.** Los artefactos con `claude-haiku-4-5-20251001`
  son de cuando la config ya pedía el nombre fechado (CHANGELOG, S03), así que no demuestran que
  el proveedor resuelva alias. El control del Models API sí lo demuestra.
- **Por qué (b) no bastaba para OpenAI.** El listado muestra `gpt-6-luna` sin variante fechada,
  pero eso no distingue «snapshot sin fecha» de «alias sin snapshot publicado». La llamada mínima
  sí: OpenAI escribe el nombre resuelto en `model` (lo hace con `gpt-5.4-nano`) y con
  `gpt-6-luna` no.
- **Del fallback no había nada guardado:** ninguna respuesta registrada vino de `gpt-6-luna`.
- **Referencia de la API de Anthropic** (skill `claude-api`, `shared/models.md`): los modelos de la
  familia 5 tienen «Full ID: –», y Haiku 4.5 tiene `claude-haiku-4-5-20251001`. Coincide con lo
  medido.

**Matiz [agnóstico]:** el `model` de la respuesta es la señal útil para detectar un cambio
silencioso solo si el proveedor resuelve el nombre en ella. Con un snapshot sin fecha, la
respuesta repite el nombre, y el control del proveedor queda como única garantía de que no se
mueve.

## D2. Fijar al snapshot — [dominio]

**Sin cambio de valor**: `claude-haiku-5-5` y `gpt-6-luna` ya son el snapshot. `.env.example`
gana un comentario que dice que los dos deben ser snapshots y que estos lo son sin fecha.
`litellm.model_cost` tiene precio para los dos (`input_cost_per_token` = 1e-07), así que
`cost_usd` no sale `None`.

## D3. Catálogo — [dominio]

**No aplica.** La clave no cambia porque el nombre no cambia: `scripts.catalog check` da
`cc22cc5ed0afcc6c · 13 entries · 0 not valid`, y `/examples` ofrece 11 en 8 temas con
`stale = 0`, igual que al cierre de S15 (`S15-uat-4.md`). No se añade `rekey`: no hay ninguna
entrada que renombrar, y un comando sin caso de uso sería código especulativo.

## D4. Aviso al arrancar con un nombre no fijado — [agnóstico]

- **Regla:** un nombre cuenta como fijado si acaba en fecha (`-YYYYMMDD` o `-YYYY-MM-DD`) **o**
  está en `PINNED_UNDATED_MODELS` (`app/config.py`), la lista de snapshots sin fecha
  verificados como en D1. Hoy son `claude-haiku-5-5` y `gpt-6-luna`. Ampliarla es un commit con
  su prueba.
- **Por qué no la regla literal del brief:** «sin forma de fecha → warning» avisaría en cada
  arranque con la configuración correcta, y un aviso que siempre está acaba ignorándose.
  Alternativas que se descartaron: solo nombres con fecha (ruido permanente), quitar D4 (la regla
  vuelve a vivir solo en la memoria de quien configura) y parar y llevarlo al chat. Salva eligió
  la lista verificada.
- **Dónde:** `Settings.unpinned_models()` es puro (lo prueba la suite). El warning
  `model_not_pinned` (`setting`, `model`) lo emite `app/main.py` justo después de
  `configure_logging`: `Settings` se construye antes de configurar el log, y emitirlo dentro del
  validador lo sacaría con otro formato. No bloquea el arranque.
- **Límite:** la regla mira la forma del nombre y la lista, no al proveedor. Un nombre fechado
  que no existe no avisa al arrancar: falla en la primera llamada (RUNBOOK §15).

## D5. La retirada de un snapshot es un cambio de huella — [agnóstico]

- **`ARCHITECTURE.md` §3**, «Modelos fijados a snapshot»: la prueba de D1 en tabla, la regla de
  D4 y la retirada como migración forzada, que cambia la identidad de la salida y la clave del
  catálogo y pasa por la puerta de evaluación (brief 6).
- **`RUNBOOK.md` §15**, «El proveedor retiró el modelo»: `NotFoundError` o error de modelo en
  `llm_call_failed`. Pasos: elegir el sustituto y comprobar que no es un alias, cambiarlo (y la
  lista si no lleva fecha), pasar la puerta. Mientras tanto, solo responde el fallback. El §2
  remite al §15 ante un `NotFoundError`.
- **Corrección de paso:** `ARCHITECTURE.md` §3 ponía `gpt-6-luna-2026-09-22` como ejemplo de nombre
  fechado. OpenAI no tiene ese nombre; pasa a `gpt-5.4-nano-2026-03-17`, que sí existe.

## Qué queda abierto

- **El tooltip `normative` del panel de fuentes** («binding text»), arriba. Decisión de texto para
  el chat.
- **El log del contenedor de dev de Salva** no mostró nada posterior al 24-11 a las 21:05 tras
  reanudar Docker Desktop, aunque la API respondía con el código nuevo (`/examples` con
  `checked = true`). No afecta a la UAT, que se hizo en `-p s16check`. No investigado.
