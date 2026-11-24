# S15 — Decisiones del brief 2b: disparadores del CI

> **Hecho:** D1–D4, en un solo fichero (`.github/workflows/ci.yml`) más la documentación. Commit en
> local sobre `s15-llmops`, **sin push** hasta diciembre. **Coste real: 0.**
>
> **Sin probar en remoto:** los minutos de Actions están agotados. La tanda de diciembre cubre este
> brief y el remoto del brief 2, y está descrita en `S15-uat-2.md`.

## 1. Cambios

| # | Qué | Dónde |
|---|---|---|
| D1 | `images` lleva `if: github.event_name == 'pull_request' \|\| github.event_name == 'workflow_dispatch' \|\| github.ref == 'refs/heads/main'`. `lint` y `test` no tienen condición | job `images` |
| D2 | `workflow_dispatch:` en `on:` | `on:` |
| D3 | `concurrency: group: ${{ github.workflow }}-${{ github.ref }}`, `cancel-in-progress: true` | nivel de workflow |
| D4 | `ruff check app tests` → `ruff check .`. Medido en local: «All checks passed!». También se actualizó el comando de lint en `COMMANDS.md` para que local y CI sean el mismo; ese fichero está en `.gitignore`, así que el cambio vive solo en local | job `lint` |

## 2. Evento → jobs que corren

| Evento | `github.ref` | `lint` | `test` | `images` |
|---|---|---|---|---|
| `push` a `s15-llmops` u otra rama | `refs/heads/<rama>` | sí | sí | **no** |
| `push` a `main` (merge) | `refs/heads/main` | sí | sí | sí |
| `pull_request` hacia cualquier rama | `refs/pull/<n>/merge` | sí | sí | sí |
| `workflow_dispatch` en cualquier rama | `refs/heads/<rama>` | sí | sí | sí |

**Concurrencia.** El grupo es por ref:

- Dos pushes seguidos a la misma rama: el segundo cancela el primero.
- El push de la rama y el `pull_request` del mismo PR tienen refs distintas, así que **no se
  cancelan entre sí**. Abrir o actualizar un PR desde una rama del repo cuesta dos veces `lint` y
  `test`, y una vez `images`. Evitarlo pide excluir del `push` las ramas con PR abierto, cosa que
  Actions no expresa, o quitar el `push` a ramas. Lo segundo cambiaría la decisión D1, así que lo
  dejo como está.
- Un `workflow_dispatch` comparte grupo con los pushes de su rama: un push posterior lo cancela.

**Lo que se pierde:** un cambio en un `Dockerfile` o en Compose que rompa el build no se ve en el
push a la rama de sesión. Se ve en el PR, o antes si se lanza `workflow_dispatch`.

## 3. Verificación

- **YAML parseado** con PyYAML:
  - `on` trae `push`, `pull_request` y `workflow_dispatch`;
  - `concurrency` y el `if` de `images` quedan como arriba.
- **`actionlint`, no ejecutado:** había que bajarlo de PyPI con `uvx` y el clasificador de
  permisos lo denegó. No lo forcé. Si se quiere, Salva puede autorizarlo o instalarlo, y pasa en un
  segundo. El brief acepta el parseo YAML como mínimo.
- **Sin ejecución remota:** sin minutos este mes, y el brief pide no hacer push.
- **Suite:** no hace falta ejecutarla; el cambio no toca código. Lint de todo el repo en verde.
