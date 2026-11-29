# S17 · Brief 2 — Decisiones

Rama `s17-reorganizacion`, un commit. Coste LLM: 0. Cierra la issue #7 (E1-35).

## 1. Recuento por grupo (26 `pending` → `ok`, `judge = chat`)

| Grupo | Casos | Fuente del veredicto |
|---|---|---|
| `UX-7-*` | 9 | `UX-uat-7.md` § Veredicto (chat, 2026-11-07) |
| `M6b-2-*` | **10** (con `-stored`) | `pre-M6b-uat-2.md` § Veredicto (2026-11-14) |
| `M6b-2b-*` | 3 | `pre-M6b-uat-2b.md` § Veredicto (2026-11-15) |
| `M6b-4-*` | 4 | `pre-M6b-uat-4.md` § Veredicto (2026-11-21) |
| **Total** | **26** | |

**Desvío del brief:** la tabla del brief dice 11 para `M6b-2-*` (suma 27), pero el registro tiene 10
y el total del hallazgo es 26 (la issue #7 dice «`M6b-2*` 13» = 10 + 3). Los 26 coinciden con el
hallazgo y cada `case_id` aparece en su `.md`; seguí sin parar y lo dejo anotado.

Rationales: la frase del veredicto de cada `.md`. Notas por caso: q12, q26 y q17 en vivo de
`M6b-4-*` (las del `.md`), y q12 y q09 en vivo de `M6b-2-*` con la nota de varianza.

## 2. Cómo se escribió

Por `load_records` → `UatRecord.model_validate` → `model_dump_json`, solo sobre las 26 líneas
`pending` (las otras 125 quedan byte a byte: una primera pasada que reescribía todo tocaba 4 líneas
de S16 por formato y se descartó). Diff: 26 líneas cambiadas.

## 3. `records check`

```
$ uv run python -m corpus.groundtruth.uat.records check
151 records valid, every response found.
$ ... check --closed UX | pre-M6b | S14 | S16
session <s>: 0 pending.        (las cuatro)
```
Antes de transcribir, `--closed UX` fallaba con 9 y `--closed pre-M6b` con 17.

## 4. Guarda

`check --closed <sesión>` (exit 1 si hay `pending`); test `TestClosedSession` (5 casos, incluido
«los registros versionados no tienen `pending`»). Checklist de `CLAUDE.md` y `corpus/RUNBOOK.md`
actualizados. Suite 2168 passed (+5), `ruff` limpio.

## 5. S11 y S12

Sin registro y sin backfill (E1-34). No hay en `CLAUDE.md`, `ARCHITECTURE.md` ni los RUNBOOK ninguna
nota que las dé por pendientes: nada que retirar.

## Veredicto

**Pasa (chat, 2026-11-28).** El desvío 10/11 era un error de la tabla del brief: el chat contó mal
`M6b-2-*`. Bien resuelto seguir con el total del hallazgo y anotarlo. Bien también escribir solo las 26
líneas, en vez de reformatear el JSONL entero.
