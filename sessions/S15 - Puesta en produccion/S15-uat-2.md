# S15 — UAT del brief 2: CI mínimo

## Cómo se ejecutó

- **Local, como en CI:** un clon limpio de `s15-llmops` en el scratchpad de CC, sin `data/` ni
  `.env`. Encima, `uv sync --frozen` y `pytest -rs` con `env -i`: `PATH` y las variables mínimas de
  Windows, y solo `ANTHROPIC_API_KEY=sk-ci-not-a-key`.
- **Remoto:** push de `s15-llmops` (`e192325`) y de `s15-ci-redcheck` a `origin`, leídas con `gh`.
  **Ningún job llegó a ejecutarse:** la cuenta agotó los minutos gratuitos de Actions de noviembre
  (`S15-decisions-2.md` §8). Se resetean en diciembre.
- **Coste:** 0.

Esta UAT es de infraestructura y no deja registros en `records.jsonl`: no hay respuesta de `/query`
que guardar.

## Comprobaciones

| # | Comprobación | Resultado | Estado |
|---|---|---|---|
| 1 | Local, como en CI: pasa igual que en el entorno de Salva, salvo los saltos de D3 | Ver el desglose | Hecha |
| 2 | Remoto: workflow en verde en `s15-llmops` | Jobs no arrancados (facturación) | **Aplazada a diciembre** |
| 3 | El CI sabe ponerse rojo | En local, sí; en remoto, jobs no arrancados (facturación) | **Aplazada a diciembre** |
| 4 | Build sin `data/` en el contexto | Ver el desglose | Hecha |

### Desglose

**1. Local, como en CI**

- **Primera medida:** 1.942 pasados, 1 saltado y **3 fallos**. Solo aparecían sin `OPENAI_API_KEY`;
  causas y arreglo en `S15-decisions-2.md` §3.
- **Tras el arreglo:** **1.945 pasados y 1 saltado.**
  - El saltado es `tests\corpus\test_uat_records.py:151`, con el motivo «the stored responses live
    in data/, not versioned».
- **En el entorno de Salva**, con `.env` y `data/`: 1.946 pasados, 0 saltados.
- **Lint** (`ruff check app tests`): «All checks passed!».
- **Compose:** las dos formas validan con `.env.example`, y sin `.env` fallan por
  `POSTGRES_PASSWORD`.

**3. El CI sabe ponerse rojo** (lo local)

Rama `s15-ci-redcheck`, con el commit `tests/test_ci_redcheck.py`, que lleva un `import os` sin usar
y `assert 1 == 2`.

- En local: ruff da 1 error (F401) y el test falla.
- Rama subida a `origin`.

**4. Build sin `data/`**

- Contexto de build: **280,5 MB → 7,5 MB** en las dos imágenes, medido con el constructor clásico.
- Las dos imágenes **completas** se construyeron con el nuevo `.dockerignore`: API, 1,18 GB, y
  front, 1,19 GB. Después se borraron.

**2 y 3. Remoto: lo que se leyó**

| Rama | Ejecución | Resultado |
|---|---|---|
| `s15-llmops` (`e192325`) | [45381106435](https://github.com/salvalcaraz080/RAG-ECSS/actions/runs/45381106435) | `lint`, `test` e `images` en rojo en ~2 s, sin pasos |
| `s15-ci-redcheck` (`ea4c9f9`) | [45381185086](https://github.com/salvalcaraz080/RAG-ECSS/actions/runs/45381185086) | Los tres en rojo en ~1 s, sin pasos |

En cada job, la misma anotación de GitHub: «The job was not started because recent account
payments have failed or your spending limit needs to be increased». La causa: Salva agotó los
minutos gratuitos de Actions del mes en un repo privado.

**Ese rojo no vale como evidencia.** No dice nada del workflow: ni del verde de `s15-llmops` ni de
que `redcheck` se ponga roja por ruff y por el test.

## Para completar (diciembre)

Una sola tanda, junto con el brief 2b (`S15-decisions-2b.md`), cuando se renueven los minutos:

1. **Push de `s15-llmops`**, que lleva el commit de 2b. Ese push corre solo `lint` y `test`, que ya
   pasan por `ruff check .`.
2. **`gh workflow run CI --ref s15-llmops`**: el workflow completo, `images` incluido. De esta
   ejecución se leen el estado y la duración de cada job (D7) y el resumen de pytest con su línea
   `SKIPPED`. Sustituye al `rerun` de 45381106435, que repetiría el workflow de `e192325`.
3. **`gh run rerun 45381185086`** (`s15-ci-redcheck`, con el workflow del brief 2): `lint` (F401) y
   `test` deben fallar, e `images` debe salir verde.
4. Borrar `s15-ci-redcheck` en local y en remoto.

Hasta entonces, la rama se queda: el `rerun` la necesita.

## Veredicto

Juicio del chat, 2026-11-24. **Brief 2 aceptado en lo medible localmente; el remoto queda abierto.**
(Vocabulario de los registros: `ok | ko | partial | spurious | pending`.)

| Comprobación | Veredicto | Razón |
|---|---|---|
| 1. Local como en CI | ok | 1.945 pasados y 1 saltado con su motivo, en un clon sin `data/` ni `.env` y con solo la clave falsa. **El hallazgo vale más que el CI:** la invariante «mismo veredicto con solo `ANTHROPIC_API_KEY`» estaba rota por una fuga de estado del fixture del Router y por dos tests frágiles. Arreglo aceptado: no cambia código de producto |
| 2. Remoto en verde | pending | Los jobs no arrancaron por facturación (minutos de la cuenta agotados). Ese rojo no es evidencia. Se completa en diciembre con el `rerun` |
| 3. CI en rojo | pending | Lo local está bien (ruff F401 y el test fallan). Falta el remoto, por la misma razón |
| 4. Build sin `data/` | ok | Contexto de 280,5 MB a 7,5 MB y las dos imágenes construyen completas |

**Desviación no aceptada:** el workflow no aplica la decisión de Salva sobre los disparadores
(`images` solo en `push` a `main` y en `pull_request`, más `workflow_dispatch`). La versión
corregida del brief es anterior al commit, pero el job `images` corre en cada push. Se corrige en el
brief 2b, que además reduce el consumo de minutos de la cuenta.

**Aceptado de lo que CC deja a elección del chat:** ampliar el lint a `ruff check .`. Cuesta lo
mismo y cubre `corpus/` y `scripts/`. Va en el brief 2b.
