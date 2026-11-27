# S17 — Reorganización post-máster (F0 del roadmap)

**Objetivo:** que el repo y las instrucciones describan el sistema real y el modo de trabajo sin
máster.

**Criterio de salida:**
- CI remoto en verde sobre `main`.
- `CLAUDE.md` de unas 200 líneas.
- Cero desvíos 2a conocidos.
- Cifras vivas en un solo sitio.
- `accepted.py gate` en `OPEN` con la misma `output_key`, o con la clave nueva aceptada por Salva si
  entra `LLM_FALLBACK_MODEL`.

**Insumos:** `Auditoria post-master/audit-report.md` y `audit-triage.md`.

| Paso | Quién | Qué |
|---|---|---|
| Instrucciones de Claude Chat | chat ✓ | `RAG-Guide/PROJECT-INSTRUCTIONS.md`. Salva las pega en el proyecto |
| Brief 1 | CC | GitHub Issues desde el triaje, docs, higiene y clave (`S17-brief-1.md`) |
| UAT `pending` | chat | Juzgar o marcar `spurious` las 26 UAT `pending` y las de S11/S12 sin registro |
| Facturación de GitHub y límites de gasto en las consolas | Salva | Desbloquea el CI |
| Tag `v1.0-master` en RAG-Guide | Salva | Antes de cualquier cambio en la Guide |

**Coste LLM:** cero, salvo que la clave cambie. Si `LLM_FALLBACK_MODEL` en la identidad mueve la
`output_key`, el cambio no afecta a la salida (solo a la clave), pero la puerta exige una aceptación
nueva: la escribe Salva tras el veredicto del chat, sin pasada real.

**Guide:** F0 no gradúa técnica. Lo único candidato es el método «docs con las cifras vivas en un
solo sitio», si el brief 1 demuestra que elimina la clase de desvío.
