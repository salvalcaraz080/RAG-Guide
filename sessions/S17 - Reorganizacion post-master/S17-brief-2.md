# S17 · Brief 2 — Transcribir los veredictos de UAT que quedaron en `pending`

**Va después del brief 1, en la misma rama `s17-reorganizacion`. Un commit.** Coste LLM: cero.

**Hallazgo (E1-35):** `records.jsonl` tiene 26 registros en `pending`. **No falta ningún juicio:** el
chat ya los había juzgado en los `*-uat-*.md`, pero el veredicto nunca se transcribió al registro.
El commit de cierre de S16 sí lo hizo; el de UX y el de pre-M6b, no.

| Casos | Veredicto | Fuente |
|---|---|---|
| `UX-7-*` (9) | `ok` | `RAG-Guide/sessions/UX - Frontend/UX-uat-7.md` § Veredicto («Pasa (chat, 2026-11-07)») |
| `M6b-2-*` (11, incluidos los `-stored`) | `ok` | `pre-M6b - Calidad del primer turno/pre-M6b-uat-2.md` § Veredicto (2026-11-14) |
| `M6b-2b-*` (3) | `ok` | `pre-M6b-uat-2b.md` § Veredicto (2026-11-15) |
| `M6b-4-*` (4) | `ok` | `pre-M6b-uat-4.md` § Veredicto (2026-11-21) |

Si el recuento por grupo no da 26, o algún `case_id` no aparece en su `.md`, parar y reportar.

## Tareas

1. Para cada uno: `verdict = ok`, `judge = chat`, y `rationale` con la frase del veredicto de su
   `.md` y la fecha. Si el `.md` trae una nota por caso (q12, q26, q17 en el de M6b-4), usar esa
   nota. Por el camino validado del registro (`records` CLI o el helper que usa el cierre de S16),
   nunca editando el JSONL a mano.
2. `records check` → todos válidos y **0 `pending`**.
3. **UAT de S11 y S12:** son anteriores al registro, sus sesiones están consolidadas y el backfill
   se descartó (E1-34). Retirar cualquier nota que las dé por pendientes, si el brief 1 no lo hizo
   ya. No se crean registros.
4. **Guarda para que no vuelva a pasar:** `records check --closed <session>` (o un nombre
   equivalente) falla si una sesión dada tiene registros en `pending`. Se documenta en el checklist
   de fin de sesión de `CLAUDE.md`: el commit de cierre ejecuta esa comprobación sobre la sesión que
   cierra.

## Entregables

- Commit en `s17-reorganizacion`, con `closes #n` sobre la issue de E1-35.
- `S17-decisions-2.md`: recuento por grupo y la salida de `records check`.
