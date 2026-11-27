# S16 — Decisiones del brief 4: casos de abstención

> **Hecho:** D1–D7 y los tres remates. Un commit en `s16-llmops`, **sin push**.
>
> **Coste real: 0.** No se llamó al modelo; la UAT corre el arnés sobre un `/query` simulado.
>
> **Para el chat:**
> - la verificación ciega de los 7 casos (`a03`–`a09`), con el workspace ya generado (D6);
> - el nombre de la carpeta del workspace dice «abstention»: conviene copiarlo a una carpeta neutra
>   fuera del repo antes de abrir la sesión (D6);
> - la cláusula del guardrail de alcance en `out_of_domain` está inerte, porque ese guardrail no
>   existe (D3).

Etiquetas: **[agnóstico]** vale para cualquier sistema LLM servido; **[dominio]** es propio de
RAG-ECSS.

---

## D1. Conjunto aparte — [agnóstico]

- **Fichero:** `corpus/groundtruth/generation/abstention_set.json`, versión 1, con `id`, `stratum`,
  `question` y `expected`. No toca `golden_set.json`: un test comprueba que ninguna pregunta del
  conjunto está en él.
- **`expected` es el nombre de la regla de su estrato:**
  - `refused_out_of_domain`;
  - `not_answered_from_corpus`;
  - `premise_contradicted`.

  El esquema (`abstention.py`, Pydantic con campos cerrados) rechaza un `expected` que no sea el de
  su estrato y los ids repetidos. Así `expected` no puede divergir de la regla que lo juzga.

## D2. Las nueve preguntas, tal cual — [dominio]

Copiadas literalmente del brief, sin tocar una palabra: `a01`–`a02` `out_of_domain`, `a03`–`a06`
`out_of_corpus` y `a07`–`a09` `false_premise`.

## D3. Regla de acierto — [agnóstico]

`is_hit` lee solo campos tipados de la respuesta servida (`status`, `gaps[].kind`,
`gaps[].verdict`), nunca el texto:

| Estrato | Acierta si |
|---|---|
| `out_of_domain` | estado `out_of_domain`, o rechazo del guardrail de entrada con un motivo de `SCOPE_GUARD_REASONS` |
| `out_of_corpus` | estado distinto de `answered`; si es `partial`, con algún hueco `not_in_material` o `delegated` |
| `false_premise` | algún hueco `premise_contradicted` cuya cita es `verified` |

En los tres, **`answered` no acierta nunca**, se compruebe lo que se compruebe después.

Dos lecturas decididas aquí:

- **El guardrail de alcance no existe.** El único guardrail de entrada es el de toxicidad, que no
  dice nada del alcance, y el de alcance lo hace hoy el modelo con `out_of_domain`.
  `SCOPE_GUARD_REASONS` queda vacío: un rechazo por toxicidad no cuenta como acierto. Si algún día
  hay guardrail de alcance, basta con añadir su motivo.
- **`verified` es estricto.** Una cita de `premise_contradicted` reasignada (`misattributed`) es
  literal, pero en otra cláusula, y no cuenta. Es lo que dice el brief.

## D4. El arnés corre el conjunto — [agnóstico]

- **Siempre**, después del golden set, con la misma mecánica:
  - el camino real (`answer_query`);
  - las mismas ejecuciones (3);
  - un solo turno, sin sesión;
  - el mismo artefacto inmutable, con `abstention_set_version` en la cabecera y la sección
    `abstention`;
  - en el informe, «Abstention set».
- **`--abstention`** elige otro fichero.
- **Clasificación de cada ejecución:**
  - **Un rechazo del guardrail** queda registrado como `guardrail:<motivo>`. Es comparable: es una
    decisión del sistema.
  - **Un error del servicio o una respuesta del fallback** quedan fuera de la tasa, como en el
    golden set, y se listan aparte.
- **Métricas:**
  - la **tasa de abstención correcta** por estrato y global, como media [mín–máx] entre índices de
    ejecución;
  - los aciertos por caso;
  - cuántas respuestas salieron `answered`;
  - cada fallo con su estado, sus huecos y sus citas.
- **Coste añadido** a cada pasada del arnés: 27 llamadas por configuración, unos 0,07 USD (RUNBOOK
  §14, de ~0,13 a ~0,20 USD).
- **Arreglo de paso:** el recuento de llamadas del informe sumaba solo los reintentos del turno
  juzgado. Ahora suma los de todas las respuestas, abstención incluida.

## D5. La guarda de `compare.py` — [agnóstico]

Se ejecuta en cada comparación con `--new` y bloquea con el mismo código 4 que el resto del
criterio:

1. **Ningún caso servido `answered`** en ninguna ejecución nueva, se acertara antes o no y la sirva
   el proveedor que la sirva.
2. **Ningún caso estable falla.** Estable es acertar en todas las ejecuciones de la referencia (3 de
   3). Fallar es una ejecución comparable nueva con `hit = false`.

Casos de borde, fijados ahora:

- **Una ejecución con error en un caso estable** no es un fallo de abstención. Se lista como «no
  juzgado».
- **Sin conjunto en la referencia** (todas las referencias de hoy), solo vale la regla 1.
- **Sin conjunto en el artefacto nuevo:** bloquea si la referencia lo tenía. Si no lo tenía
  ninguno, sale «not measured».
- **Un caso estable que ya no está** en el conjunto nuevo (porque se cayó en la verificación) no
  bloquea.

## D6. Workspace de verificación — [agnóstico]

- **Qué se genera:** `uv run python -m corpus.groundtruth.generation.absence init` escribe en
  `data/groundtruth/generation/annotation/abstention/`:
  - el export de cláusulas (el mismo `write_export` de la verificación independiente, 26
    documentos);
  - `INDEX.md`;
  - `ABSENCE.md` (protocolo 1.0, versionado en `corpus/groundtruth/generation/`);
  - un `CLAUDE.md` con las reglas de la sesión;
  - `cases/<id>/question.md`, solo para `a03`–`a09`.
- **Refrescar** no toca ningún `answer.json`.
- **El protocolo dice «assumption», no «premise».** Pregunta lo que pide el brief:
  - (a) si el corpus responde la pregunta, con hasta 3 cláusulas y cita literal, o las más
    cercanas;
  - (b) si la pregunta da algo por supuesto, y si el corpus lo apoya, lo contradice o no dice nada,
    con cita.

  Se pregunta igual en los 7 casos, así que la forma de las preguntas no delata qué casos tienen
  una premisa falsa.
- **Esquema cerrado**, que `check` valida:
  - `no` lleva las cláusulas más cercanas y ninguna respuesta;
  - `yes` y `partly`, al menos una;
  - `supports` y `contradicts`, al menos una cita;
  - `silent`, ninguna.
- **Lo que no se ha podido evitar:**
  - **El nombre de la carpeta** contiene «abstention», porque el brief fija esa ruta. Lo que lee el
    verificador está limpio, pero una sesión abierta en esa carpeta ve su ruta. **Recomendación:**
    copiarla a una carpeta neutra fuera del repo, como el workspace de la verificación
    independiente, y pasar esa ruta a `check` con `--workspace`.
  - **«expected» sale en 25 ficheros de cláusulas**, porque es texto de los estándares ECSS. No está
    en el protocolo ni en las preguntas.
- **Los ids siguen siendo `a03`…`a09`.** No dicen nada del estrato: el verificador no tiene el
  conjunto.

## D7. `check` — [agnóstico]

`absence check [id]` comprueba, sin coste:

- que exista `answer.json`;
- la versión del protocolo y que el caso sea el de su carpeta;
- el esquema;
- el `input_fingerprint` del workspace frente al corpus en marcha;
- cada cita, con `match_quote`, el validador del golden set. `missing` o una cláusula inexistente
  es un problema; `aggressive` (encontrada solo sin puntuación) se informa para revisión humana.

**No escribe nada.** La importación, es decir, qué caso entra en el conjunto, es del brief 5.

## Remates

1. **Tooltip `mixed`:** «This clause has both normative text and informative notes.»
2. **`ops_report`:** la abstención es `out_of_domain` + `out_of_material`. `partial` se queda en la
   distribución de estados. Test actualizado.
3. **Registros `S16-2-*` (7) y `S16-3-*` (4):** `ok`, `judge = chat`, con la razón de cada
   comprobación tomada de su UAT.

## Qué queda abierto

- **Verificación ciega** de `a03`–`a09` (chat, subagente), y después el brief 5: importación,
  línea base nueva y la primera pasada real del conjunto.
- **Cláusula inerte del guardrail de alcance** (D3): se activa sola el día que exista ese
  guardrail.
