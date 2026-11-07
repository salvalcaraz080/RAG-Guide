# UX — Brief 5: revisión del catálogo y decisiones del chat

> Respuesta del chat a la parada del brief 5. `verdicts.json` está relleno en
> `data/catalog/review/20261106T135312Z/`. CC: `approve`, y sigue con la UAT, docs y commit.

## 1. Veredictos

Revisión independiente (subagente Opus, solo con el workspace) y juicio de producto del chat.
**9 aprobadas, 17 rechazadas.**

| Tema | Aprobadas |
|---|---|
| Verification & ISVV | q04, q15, q19 |
| Metrics & quality | q10, q25 |
| Configuration & problems | q02 |
| Documentation & DRDs | q11 |
| Product assurance | q21 |
| Criticality | q23 |
| Life cycle & reviews | — |
| Reuse & COTS | — |

El chat corrige dos aprobaciones del subagente: **q22 → reject** (delega en Q-ST-20, que está
indexado) y **q26 → reject** (el hueco repite la pregunta ya respondida). Confirma **q04**: los
criterios de «warranted» solo existen como NOTE informativa, así que el hueco normativo es honesto.

**Un tema sin entradas aprobadas no se muestra** (ni en el estado vacío ni en «Examples»). Las
rechazadas siguen en el golden set como consultas, sin respuesta aprobada.

## 2. Decisiones sobre lo que CC señaló

| Punto | Decisión |
|---|---|
| q08, q14 y q28 sin tema | Bien: fuera |
| `cost_usd = 0`, `usage = None` al servir | Bien. En el diagnóstico de dev: «Served from catalog · generation cost $X» (del artefacto), no «unknown» |
| Clic en «Examples» con conversación en curso | **Cambia:** conversación vacía → pregunta. Con mensajes → `st.dialog` «Start a new conversation with this example?» (Start / Cancel); Start abre conversación nueva y se sirve del catálogo. Nunca se responde un ejemplo en vivo con el historial de otra conversación |
| Degradaciones que bloquean | Bien (`routing_filter_empty`, `table_labels_unavailable`). `xref_over_limit` no bloquea, pero **se imprime en la cabecera del `.md` de revisión** para el revisor |
| Pills cortadas con «…» | Bien, con la pregunta completa al pasar el ratón; el clic envía la pregunta entera |

## 3. Hallazgo de producto (no es de UI): para `ARCHITECTURE.md` §7

17 de 26 primeros turnos del golden set no valen como respuesta de referencia. Patrones:

1. **Respuestas de plantilla (DRD) que omiten puntos** que están en el verbatim citado y se leen como
   completas (q01, q17, q18, q27).
2. **Fallos de retrieval servidos como huecos del corpus** (q20 fila del Annex R, q01 Table A-1
   truncada, q24 plantilla del SCF no recuperada).
3. **`delegated` a un estándar indexado** («leave to another document» para M-ST-80, Q-ST-20)
   (q12, q22). Ya estaba abierto en §7; ahora con casos.
4. **Huecos declarados que contradice la propia respuesta** o que repiten la pregunta (q05, q26, q29).
5. **Citas colgantes** que acaban en «…following:» sin la lista (q09, q25).
6. **Citas repetidas** al final de una viñeta (q02, q10, q12, q24).
7. **Errores de contexto en material informativo** (q07 numeración de modelos, q13 cláusula de
   seguridad fuera de contexto) y **respuesta a la pregunta vecina** (q16).

CC lo registra en §7 con los ids. **No se arregla en esta sesión**: es materia de una sesión de
calidad de generación y retrieval, donde este catálogo sirve de medida (tasa de aprobación).
