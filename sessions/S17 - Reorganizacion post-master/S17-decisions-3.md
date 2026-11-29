# S17 · Brief 3 — Decisiones

Rama `s17-reorganizacion`, un commit. Coste LLM: 0. `closes #6` (E4-14, que el brief 1 abrió y este
cierra del todo: la clave nueva queda aceptable sin regenerar).

## Las dos líneas para Salva (en este orden)

```powershell
uv run python -m corpus.groundtruth.generation.accepted carry --accepted-by "Salva, 2026-11-28: LLM_FALLBACK_MODEL no mueve la salida evaluada (S17-3)"
uv run python -m scripts.catalog rekey
```

Después: `accepted check` → `MATCHES`, `accepted gate` → `OPEN`, `scripts.catalog check` → 13 válidas,
y se commitea `accepted.json` y `catalog.json`. CC **no** las ejecutó contra los ficheros reales
(`accepted_by` lo escribe quien acepta).

## Qué se implementó

- `CARRY_ALLOWED = {"settings.LLM_FALLBACK_MODEL"}` en `accepted.py`, con su porqué en un comentario;
  `catalog rekey` la importa.
- `accepted.py carry --accepted-by`: la identidad nueva debe diferir de la aceptada solo en la lista
  blanca; cualquier otra diferencia rechaza y la nombra. Exige que el registro vigente esté aceptado.
  Conserva `artefact` y `sha256`; añade `carried_from`, `carried_components` y `accepted_by`.
  `gate` no cambió: una aceptación heredada es un registro como otro.
- **`check` en un registro heredado** (no estaba en el brief): la clave y la identidad ya no son las
  del artefacto, así que `check` compara contra `carried_from` y exige que lo que difiere del
  artefacto sean exactamente `carried_components`, todos de la lista blanca. Sin esto, `check`
  fallaba tras el `carry`.
- Un segundo `carry` conserva la clave evaluada original en `carried_from`.
- El consejo de `gate` distingue «solo componentes heredables» (apunta a `carry`) de «evaluación nueva».
- `scripts.catalog rekey [--catalog P] [--accepted P]`: se niega si la clave del código no está
  aceptada (dice que falta el `carry`) o si una entrada difiere en otro componente (todo o nada).
  Reescribe `validity_key`, `identity` y `rekeyed_from` (campo nuevo, opcional, de `CatalogEntry`).
- `rekey` no usa la base: la identidad de destino sale de `code_identity()` + `accepted.json`.

## Pruebas

Suite: 2182 passed (+14: carry, check heredado, rekey, CLI); `ruff` limpio. Contra **copias** de
`accepted.json` y `catalog.json` reales (sha256 de los originales sin cambios):

```
rekey sin carry          refused: ... run `accepted carry` first      exit 1
carry sin --accepted-by  refused: accepted_by is required             exit 1
carry (copia)            carried cc22cc5ed0afcc6c -> bd42221b07a23663 (settings.LLM_FALLBACK_MODEL)
check (copia)            generation_20261126-143609.json · bd42221b07a23663: MATCHES
gate (copia)             OPEN
rekey (copia)            13 entries moved to bd42221b07a23663   -> 13 con validity_key nueva,
                         rekeyed_from = cc22cc5ed0afcc6c
```

## Project (Tarea 3)

El Project ya existía («RAG-ECSS Product Launch», creado por Salva, con las 75 issues): no se creó otro.
- Campo **Status** reemplazado por Backlog · Ready · In progress · Review · Done.
  Estado inicial: #1–#7 `Review` (hechas en la rama, a la espera del merge), #8–#11 `Ready`
  (I0), el resto `Backlog`.
- **No hecho por la API:** las vistas y la automatización por defecto (auto-añadir, cerrar → Done).
  El Project ya trae las vistas «Status board», «Current iteration», «Prioritized backlog» y
  «Roadmap»; los workflows se activan en ⋯ → Workflows.

## Veredicto

**Pasa (chat, 2026-11-28).**
- **Que `check` compare contra `carried_from`:** fuera del brief, pero necesario. Sin ello, el primer
  `carry` dejaba `check` en rojo. Correcto.
- **Usar el Project que ya existía, en vez de crear otro:** correcto. Los workflows (cerrar → Done,
  añadir solo) los activa Salva en ⋯ → Workflows.
- La aceptación quedó registrada con `accepted_by` de Salva en `b3e9e3f`.
