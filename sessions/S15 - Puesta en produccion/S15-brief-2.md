# S15 — Brief 2: CI mínimo

> Rama `s15-llmops`, sobre el commit del brief 1 (`6c85639`).
> **Coste real: 0.** Ninguna llamada a proveedor: CI corre sin credenciales reales.
> Contexto: `S15-resumen.md` §5 y §7 (hueco H7) y `S15-uat-1.md` (veredicto).

## Objetivo

Que cada push y cada PR pasen por una comprobación automática y reproducible: lint, la suite de
contrato y el build de las dos imágenes. Sin depender de que CC la corra en local, y sin que CI
pueda gastar un token.

## Decisiones

| # | Decisión | Porqué |
|---|---|---|
| D1 | **Un workflow, `.github/workflows/ci.yml`**, en `push` (todas las ramas) y `pull_request`. Tres jobs en paralelo: `lint` (ruff, con los mismos comandos que usa hoy el repo; si `ruff format --check` no se usa en local, no se añade), `test` (`uv sync --frozen` y `pytest` con el `addopts` actual, que ya excluye `real_llm`) y `images` (`docker build` de la API y del front, sin push). Python 3.11, `uv` 0.11.15 (la versión fijada en el brief 1) con caché de `uv` | Lo mínimo que convierte «la suite pasa» en una garantía y no en una costumbre. Sin CD: no hay destino de despliegue |
| D2 | **Ningún secreto real.** El job `test` define claves falsas (p. ej. `ANTHROPIC_API_KEY=sk-ci-not-a-key`) solo para que `Settings` arranque. No se crea ningún secreto en GitHub | Si un test intentara llamar a un proveedor, fallaría. El repo ya tiene el guard de red (`allow_network`, `tests/test_network_guard.py`), y la ausencia de credenciales es la segunda barrera. Comprobar que el guard está activo en CI igual que en local |
| D3 | **Tests que dependen de lo que no está en git.** `data/processed/` y otros artefactos no versionados no existen en el runner. Inventariar qué tests los leen. Esos tests **se saltan con un motivo explícito** cuando el artefacto falta (un marcador, p. ej. `needs_artifacts`, o un `skipif` en una fixture común), nunca en silencio. El resumen de pytest en CI tiene que mostrar cuántos se saltan y por qué. **Si son más del 10 % de la suite, o si saltarlos deja sin cubrir el contrato de `/query`, se para y se reporta** antes de tocar nada | Un CI verde que se salta media suite en silencio es peor que no tener CI. Lo que sí debe cubrir CI sin datos es el código que rodea al modelo: prompt, parseo, validación, composición y errores |
| D4 | **Tests que necesitan Postgres**, si los hay: un `services: postgres` con la imagen `pgvector/pgvector:pg16` en el job `test`, solo si ya existen tests de integración que hoy usan la base en local. Si no existen, no se añade el servicio | No se escriben tests nuevos de integración en este brief, solo se hace que los existentes corran |
| D5 | **Validar la configuración de Compose:** `docker compose -f docker-compose.yml config -q`, y lo mismo con el override, con variables falsas para los `${…:?}`. Va en el job `images` | El brief 1 movió media configuración entre ficheros, y un error ahí no lo coge ningún test de Python |
| D6 | **`data/` fuera del contexto de build** en `.dockerignore`. Ningún `COPY` lo usa, e `init` lo monta en solo lectura | Reserva del brief 1: alarga el build en local. En CI la carpeta no existe |
| D7 | **Duración:** el workflow completo tarda menos de 10 min. Si no, anotar qué job y por qué, sin optimizar más allá de la caché de `uv` y la de capas de Docker de las acciones estándar | Un CI lento es un CI que se evita |

## UAT (por CC)

1. **Local, como en CI:** `pytest` con un entorno sin `.env` y con las claves falsas (por ejemplo
   `env -i` más las variables mínimas). Pasa igual que con el entorno de Salva, salvo los saltos
   de D3, que se listan.
2. **Remoto:** push de la rama `s15-llmops` a `origin` (no a `main`) y el workflow en verde.
   Anotar la URL de la ejecución, la duración por job y el resumen de pytest (pasados, saltados con
   su motivo).
3. **El CI sabe ponerse rojo**, comprobado sin ensuciar la rama: en una rama temporal
   `s15-ci-redcheck`, un commit con un test que falla a propósito y un error de ruff. Los dos jobs
   en rojo. Después se borra la rama, en local y en remoto.
4. **Build:** las dos imágenes construyen sin `data/` en el contexto. Anotar el tamaño del contexto
   antes y después.

Si una comprobación falla y no se arregla dentro del alcance de su decisión, **CC no itera**:
reporta el porqué y para.

## Pendiente del brief 1 (sin decisión nueva)

Pasar los 8 registros `S15-1-*` de `pending` a `pass`, según el veredicto de `S15-uat-1.md`.

## Entregables

- `S15-decisions-2.md` y `S15-uat-2.md` en `RAG-Guide/sessions/S15 - Puesta en produccion/`.
- `ARCHITECTURE.md` §6 (CI: qué corre, qué no y por qué no hay secretos), `CLAUDE.md` (que CI
  existe y qué mira) y una entrada en `CHANGELOG.md`.
- **Un commit** en `s15-llmops`, más el push de esa rama.

## Qué NO hacer

- No crear secretos en GitHub ni ningún job que llame a un proveedor.
- No añadir la puerta de evaluación disparada por la huella de validez: es de S16.
- No configurar protección de ramas ni nada en los ajustes del repo de GitHub: es decisión de Salva.
- No hacer push a `main` ni mergear.
- No escribir tests nuevos para subir la cobertura.
