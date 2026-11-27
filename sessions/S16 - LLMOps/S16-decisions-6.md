# S16 — Decisiones del brief 6: puerta de evaluación por evidencia (CI y arranque)

> **Hecho:** D1–D6. `accepted_by` lo rellenó Salva; `gate` sale en verde (OPEN, salida 0).
>
> **Coste real: 0.** Ninguna llamada al modelo.
>
> **Para el chat:**
> - la comparación con octubre sale en rojo con el criterio nuevo (D5);

Etiquetas: **[agnóstico]** vale para cualquier sistema LLM servido; **[dominio]** es propio de
RAG-ECSS.

---

## D1. `accepted.py gate` — [agnóstico]

**Qué recalcula, sin base, sin red y sin `.env`:**

- **Del código:**
  - el digest del prompt y del esquema, con `active_prompt_digest(gap_kinds=)` en el modo del
    default de `GENERATION_GAP_KINDS`;
  - los defaults de `Settings`, leídos de la clase (`model_fields[...].default`), así que ni el
    entorno ni el `.env` entran. Son los mismos nombres que la clave del catálogo:
    `catalog.identity_setting_names()`, compartido.
- **De lo versionado:**
  - la huella del corpus, de `golden_set.json` (`input_fingerprint`);
  - el modelo de embeddings, el default del código (`embedding.DEFAULT_MODEL`).

**Desviación:** el brief pide comparar el modelo de embeddings con «el que declara
`golden_set.json`», pero ese fichero no declara ninguno. Se usa el default del código, que es lo que
CI puede ver. No se ha tocado el golden set para añadirlo, porque es un artefacto versionado con
su protocolo.

**Falla (sale con 1)** por cualquiera de estas causas, cada una en su línea:

- `component changed: <componente>`, con la misma lista que da el arranque
  (`catalog.identity_differences`): `input_fingerprint`, `embedding_model`, `prompt_digest` o
  `settings.<NOMBRE>`;
- `output_key` no es el digest de la identidad registrada;
- `accepted_by` vacío.

**Qué dice para abrirla:**

- **si cambió un componente,** los cuatro pasos: pasada, `compare.py` contra el aceptado,
  `record` y `accepted_by` tras el veredicto del chat;
- **si solo falta la aceptación,** solo eso.

## D2. `accepted_by` vacío es no aceptado — [agnóstico]

- **La regla está hecha:** `gate` falla con `accepted_by is empty: the evaluation is recorded, not
  accepted`. Un valor de solo espacios cuenta como vacío.
- **El relleno no lo hizo CC.** El clasificador de seguridad de la sesión denegó la escritura de
  `accepted_by` en `accepted.json`, porque es un campo de aceptación humana, y no se rodeó.
- **Lo rellenó Salva** con el valor del brief:

  ```json
  "accepted_by": "chat: S16 brief 5 verdict, 2026-11-26",
  ```

- **Antes del relleno, `gate` salía en rojo solo por eso** (UAT 1 y 3); después, OPEN.

## D3. En CI, un paso del job `test` — [agnóstico]

- El paso se llama `Evaluation gate` y va después de la suite, en el mismo job.
- Lleva `if: ${{ !cancelled() }}`: corre aunque la suite falle, para que un rojo de la suite no
  oculte el de la puerta.
- No hace falta nada nuevo en el job. La `ANTHROPIC_API_KEY` falsa ya basta para que `Settings`
  arranque al importar `llm_service`.

## D4. Arranque y `ops_report` — [agnóstico]

**Arranque:**

- **Dónde:** en `load_catalog`, que es donde ya se calcula la identidad real. Corre al arrancar y,
  si la base no responde, en la primera petición que la consiga.
- **Qué registra:** `check_accepted_identity` compara la identidad con la de `accepted.json`:
  - `output_identity_not_accepted` (warning), con `components`, `accepted_key` y `system_key`;
  - `output_identity_accepted` (info) si coinciden;
  - `output_identity_unchecked` si no puede leer el fichero.
- **No bloquea.**
- **La imagen copia `accepted.json`**, en una línea nueva del `Dockerfile`. Sin ella, el arranque
  en Compose daría siempre `unchecked`.

**`ops_report`:**

- **Aviso nuevo:** «N request(s) under an output identity that is not the accepted evaluation's»,
  con cada clave y su recuento.
- **Qué filas cuenta:** solo las que no son del modo de evaluación, como el resto de avisos.
- **Una fila sin clave no cuenta:** es una identidad que no se pudo calcular, no una distinta.
- **Convive con el aviso de cambio de identidad,** que salta por otra razón: dos claves dentro del
  periodo.

## D5. Citas fuera de su afirmación, por tasa — [agnóstico]

**El criterio:** `MAX_QUOTE_OUTSIDE_RISE = 0.01`. Bloquea si `tasa nueva − tasa de la referencia >
0,01`. La resta se redondea a 9 decimales para que una subida de exactamente 1 punto pase. Una
referencia sin citas cuenta como tasa 0.

**Las dos comparaciones del brief 5, con el criterio nuevo y sin pasada nueva:**

| Referencia | Citas fuera | Veredicto | Salida |
|---|---|---|---|
| Noviembre (`doc_pointers`, v3) | 33 de 762 (4,3 %) → 35 de 849 (4,1 %) | PASS | **0** |
| Octubre (`gaps`, v2) | 6 de 323 (1,9 %) → 35 de 849 (4,1 %) | FAIL, +2,2 puntos | **4** |

- **Contra noviembre** la comparación queda limpia: era el único rojo que tenía.
- **Contra octubre** sale en rojo, pero esa tasa agrupada no es comparable:
  - la referencia tiene 14 consultas del golden set v2, y la medición nueva tiene 29 de la v3;
  - la tasa no se empareja por consulta.

  Se informa y no se cambia nada.

## D6. Documentado como flujo — [agnóstico]

- **`ARCHITECTURE.md` §5:** la puerta, el arranque, `ops_report` y el flujo «cambiar algo que
  mueve la salida». El criterio por tasa en la descripción de `compare.py`.
- **`ARCHITECTURE.md` §6, CI:** el paso nuevo y qué no hace.
- **`corpus/RUNBOOK.md` §14:**
  - `gate`;
  - qué cuenta como cambio de identidad;
  - el flujo en cuatro pasos, con quién acepta: el chat, por escrito; CC no se acepta a sí mismo;
  - el criterio por tasa en la salida de `compare.py`.
- **`RUNBOOK.md` §20:** `output_identity_not_accepted`, con qué mirar, cómo leer `components` y
  qué hacer. §17 enlaza el aviso nuevo.
- **`CLAUDE.md`:** la regla «Identidad de salida» en la tabla de cómo se ejecuta un brief, más el
  estado y CI.

## Qué queda abierto

- **Octubre en rojo por tasa** (D5): solo informativo, porque la referencia no es comparable.
- **`a08`:** debilidad conocida. El disparador es que se repita en la próxima pasada o en tráfico
  real; el prompt no se ha tocado.
