# S15 — Brief 2b: disparadores del CI

> Rama `s15-llmops`, sobre `e192325`. **Coste real: 0.** Corrige una desviación del brief 2
> (`S15-uat-2.md`, veredicto). Es pequeño: un solo fichero más la documentación.

## Decisiones

| # | Decisión | Porqué |
|---|---|---|
| D1 | **`images` solo en `push` a `main` y en `pull_request`**: `if: github.event_name == 'pull_request' \|\| github.ref == 'refs/heads/main' \|\| github.event_name == 'workflow_dispatch'` en el job. `lint` y `test` siguen en cada push | Decisión de Salva (brief 2, D1 corregido). `images` es el job más caro |
| D2 | **`workflow_dispatch`** en `on:`, para lanzar el workflow completo a mano en cualquier rama | Permite probar `images` en la rama de sesión sin esperar al merge |
| D3 | **`concurrency`**: `group: ${{ github.workflow }}-${{ github.ref }}` con `cancel-in-progress: true` | Dos pushes seguidos a la misma rama no pagan dos ejecuciones completas |
| D4 | **Lint ampliado a `ruff check .`** | Lo propuso CC: el mismo coste y cubre también `corpus/` y `scripts/`, que ya pasan |

## Verificación (sin minutos, este mes)

- `actionlint`, o como mínimo un parseo YAML del workflow, sin errores.
- Razonarlo en `decisions` con la tabla evento → jobs que corren: push a una rama, push a `main`,
  PR y `workflow_dispatch`.
- **No hacer push de este cambio hasta diciembre:** con los minutos agotados, cualquier push sale en
  rojo por facturación y no aporta nada. El commit queda en local, en `s15-llmops`.

El remoto del brief 2 (los `rerun`) se completa en diciembre junto con este, en una sola tanda:
`workflow_dispatch` sobre `s15-llmops` y el `rerun` de `s15-ci-redcheck`. Las instrucciones van en
`S15-uat-2.md`.

## Entregables

`S15-decisions-2b.md` (corto). `ARCHITECTURE.md` §6 y `CLAUDE.md`, si describen los disparadores.
Una entrada en `CHANGELOG.md`. **Un commit**, sin push.
