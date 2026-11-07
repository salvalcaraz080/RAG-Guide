# UX — UAT del brief 1: carcasa nativa

Render de la carcasa, **claro y oscuro, 1440 y 390 px**, capturado con Playwright
(`scripts/ux_captures.py --brief 1`) contra el **backend de fixtures** (`scripts/ux_fixture_backend.py`,
retardo 6 s): sin coste, y cada escena pinta un payload real capturado en §4 de `UX-decisions-1.md`.
Front local con Streamlit 1.67.0: producción (`FRONTEND_ENV=production`, :8503) y desarrollo (:8502).
El contenedor reconstruido carga la misma página con la fuente Plex (humo sin consulta).

Payloads en `data/groundtruth/generation/runs/uat_ux_1_20261106.json`; un registro por caso en
`corpus/groundtruth/uat/records.jsonl` (`session = "UX"`, `brief = 1`), `verdict = pending`
(`records check`: 31 válidos). **Juzga el chat.**

> **La latencia de las capturas no es representativa:** es el retardo del backend falso más el
> reintento IPv6 de `localhost` en Windows (~10,6 s). La latencia real la mide la pasada final del
> brief 2.

Las capturas de este brief se podaron: el estado vigente lo muestran las del brief 4, en `data/groundtruth/uat/screens/ux/brief-4/` (repo RAG-ECSS, sin commitear).

| Caso | Escena | Premisa | Qué comprobó CC |
|---|---|---|---|
| `UX-1-empty` | `empty_*` | Estado vacío con qué cubre el corpus y 4 preguntas de ejemplo de un clic; sin «Demo interface» | Las 4 pills con la pregunta completa; un clic lanza la consulta (es el mismo camino que `pending_question`, probado al escribir) |
| `UX-1-waiting` | `waiting_*` | Solo tiempo transcurrido y rango habitual, sin fases; cierra con la latencia | «Searching the standards and writing the answer… 3 s (usually 10–20 s)»; al terminar «Answer ready in X s». El estado vacío desaparece al enviar (sin «fantasmas») |
| `UX-1-answered` | `answered_*` | Insignia Answered encima del texto | Insignia + latencia en una fila; la traza de evidencia es la de antes, adaptada al tema (el rediseño es el brief 2) |
| `UX-1-refusal` | `refusal_*` | Un rechazo es su mensaje con «Out of scope», sin evidencia | Sin «Cited» ni «In context» |
| `UX-1-limits` | `limits_*` | «Technical limits» da el número de referencias no seguidas, sin lista | «1 cross-reference was not followed (limit reached).» |
| `UX-1-sidebar-prod` | `sidebar_prod_*` | Sidebar de producción: New conversation y About, sin diagnóstico | En 390 px se abre con su botón |
| `UX-1-sidebar-dev` | `sidebar_dev_*` | Sidebar de dev con métricas y desplegables | 6 `st.metric`, línea de modelo, presupuesto, y desplegables de prompt, verificación, degradaciones y evidencia cruda |
| `UX-1-review` | `review_*` | `needs_review` añade «Needs review» junto al estado y mantiene el aviso | Payload **sintético** (`synthetic_needs_review`) |

## Qué mirar al juzgar

1. **Tema:** contraste del texto secundario (`st.caption`) en claro; el acento acero en oscuro.
2. **Cabecera:** la insignia «26 standards indexed» es una constante (`UX-decisions-1.md` §2.1).
3. **Pills largas en 390 px:** la pregunta completa ocupa hasta tres líneas por pill. Se eligió así
   para enseñar el registro; la alternativa es una etiqueta corta.
4. **Partial en azul:** se pintó como información, no como aviso.

## Veredicto

**Pasa (chat, 2026-11-06).** Todos los casos `UX-1-*` → `pass`. Notas que pasan al brief 3:
el texto de «About» en la sidebar tiene poco contraste en claro; las pills con la pregunta completa
se mantienen (enseñan el registro); `partial` en azul, correcto. La caja «Answer ready in X s» que
queda tras la espera duplica la latencia de la fila de insignias (se corrige en el brief 3).
