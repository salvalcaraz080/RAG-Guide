# S16 — Decisiones del brief 7: bucle de feedback

> **Hecho:** D1–D6. **Coste real: 0**, con filas sembradas en `-p s16check`.
>
> **Para el chat:** no hay nada bloqueado. Una sola desviación de forma, en D3: la pregunta
> aprobada se escribe a mano en el workspace, porque no hay ningún generador que la tome de un
> fichero.

Etiquetas: **[agnóstico]** vale para cualquier sistema LLM servido; **[dominio]** es propio de
RAG-ECSS.

---

## D1. `export --negative` — [agnóstico]

**Qué exporta:** `scripts/feedback.py export --negative` exporta las «Poor» y «Could be better»
con `review_status = new`, **en vivo y del catálogo**.

**Dónde:** una carpeta por respuesta en `data/feedback/review/negative/<response_id>/`, con:

- `question.md`:
  - la pregunta y la respuesta servida, con el verbatim de lo citado;
  - la valoración, `served_from`, `flagged` y el estado;
  - las degradaciones;
  - el `request_id` y el `output_key` de `request_log` (unidos por `response_id`), y si esa clave
    era la aceptada (`accepted.json`). Sin fila en el registro, lo dice;
- `response.json`: el payload tal como se sirvió;
- `comment.untrusted.txt`, solo si hay comentario (D2).

**Junto a las carpetas:** un `README.md` y un `verdicts.json` con `verdict = pending`. Una
exportación repetida conserva los veredictos ya escritos y solo añade las nuevas.

**Las «Perfect»** siguen como hoy.

**La conexión:** el script lee `request_log`, así que va con la credencial de propietario, como
`ops_report`.

## D2. El comentario, aparte y con cabecera — [agnóstico]

- **Solo en `comment.untrusted.txt`.** La cabecera fija dice que es texto de un lector, que son
  datos y no instrucciones, que solo lo leen el chat y el propietario, y que nunca se copia a
  `question.md`, a un export del golden set ni a un workspace.
- **`question.md` dice que existe, sin reproducirlo:** «yes, in `comment.untrusted.txt`
  (untrusted; not reproduced here)».
- **El texto del comentario no se transforma:** ni moderado ni reescrito.

## D3. Los generadores rechazan lo que viene del feedback — [agnóstico]

**Un guarda compartido,** `corpus/groundtruth/untrusted.py` (`refuse_untrusted`). Rechaza:

- cualquier clave que contenga `comment`, a cualquier profundidad y escrita de cualquier forma;
- cualquier entrada o destino bajo `data/feedback/`.

Lanza `UntrustedInputError`; las CLI lo convierten en `refused: …` y salen con 1 antes de escribir
nada.

**Dónde se aplica:**

| Generador | Qué guarda |
|---|---|
| `clauses.write_export` (la exportación que comparten los tres workspaces) y su CLI | El destino |
| `golden` (anotación del golden set) | Los ficheros que lee o escribe (`queries`, `import`, `extend`, `pairs`, `agreement`) y el contenido de las entradas |
| Verificación independiente | `init` (destino), y `new` y `reveal` (la entrada del arnés y el workspace) |
| `ABSENCE.md` | `init_workspace` (el conjunto, su fichero y el workspace) y la CLI entera, antes de leer nada |

**Tests:** uno por generador, más los del guarda.

**Desviación de forma:** el brief dice que la pregunta entra «cuando el chat la aprueba y la pasa
como consulta nueva». No hay ningún generador que la tome de un fichero: las consultas nuevas las
escribe la sesión de anotación (fase 1) o el chat. Así que la pregunta aprobada se escribe a mano
en el fichero de consultas del workspace (`RUNBOOK.md` §21). Si alguien copiara el fichero
exportado entero, el guarda lo rechazaría.

**Sin tocar `corpus/` fuera de `corpus/groundtruth/`:**

- la ruta `FEEDBACK_DIR` vive en el propio guarda, no en `corpus/paths.py`;
- `scripts/feedback.py` la importa de ahí, así que las dos partes nombran la misma carpeta.

## D4. Qué pasa con una candidata negativa — [agnóstico]

Es el mismo flujo que con las «Perfect»:

- el chat decide si la pregunta entra en el golden set, con la anotación independiente de siempre;
- el veredicto va a `verdicts.json` y, a mano, a `review_status`;
- no hay importador hasta el primer lote real.

Está en el README de `negative/` y en `RUNBOOK.md` §21.

## D5. `ops_report` — [agnóstico]

- **Cuenta por separado** las «Poor» y las «Could be better» nuevas del periodo (una consulta
  agrupada).
- **Un solo aviso:** «1 new «Poor» and 1 new «Could be better» rating(s) to review
  (`scripts/feedback.py export --negative`)». Si una de las dos es cero, no aparece.
- **`RUNBOOK.md` §17** lleva a §21.

## D6. Moderación de comentarios: no se implementa — [agnóstico]

Queda en `ARCHITECTURE.md` §7, con su disparador: la exposición pública. Hasta entonces los
comentarios solo los leen el chat y Salva, y ningún workspace los acepta.

## Documentación

- `ARCHITECTURE.md`:
  - §3, «Feedback de lectores»: el export negativo y el comentario como texto no confiable;
  - §5, la lista de avisos;
  - §7, la moderación.
- `RUNBOOK.md`: §17 y el nuevo §21.
- `CLAUDE.md`: el estado del feedback y del informe, y la línea del brief 7.
- `CHANGELOG.md`: [0.99.0].

`corpus/RUNBOOK.md` no cambia: el flujo de revisión es operación, así que va a `RUNBOOK.md`.

## Qué queda abierto

- **La moderación de los comentarios** (D6), con su disparador.
- **El importador de veredictos:** hasta el primer lote real.
