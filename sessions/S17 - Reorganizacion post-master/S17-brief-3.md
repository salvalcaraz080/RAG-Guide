# S17 · Brief 3 — Llevar la aceptación y el catálogo a la clave nueva, y crear el Project

**Va después del brief 2, en `s17-reorganizacion`. Un commit.** Coste LLM: cero.

## Contexto

El brief 1 metió `LLM_FALLBACK_MODEL` en la identidad: `cc22cc5ed0afcc6c` → `bd42221b07a23663`. **La
salida servida no cambia**: el modelo de respaldo solo responde cuando falla el primario, y las
respuestas evaluadas y las del catálogo las escribió el primario. Aun así, hoy el gate está `CLOSED` y
el catálogo tiene 13 entradas no válidas.

Hay dos soluciones posibles:
1. **Regenerar:** el arnés y las 13 del catálogo con `generate` + `approve`. Cuesta llamadas y, sobre
   todo, una revisión nueva de 13 respuestas que difieren solo por la varianza.
2. **Arrastrar la evidencia ya aceptada a la clave nueva,** limitado a los componentes que por
   construcción no cambian la salida evaluada.

**Decisión del chat: la 2, con una lista blanca cerrada.** Es la más simple, y hacer la 1 por un
componente que no mueve la salida sería gastar sin señal.

## Tarea 1 — `accepted.py carry` (lo escribe Salva, no CC)

- Un subcomando que registra en `accepted.json` una aceptación nueva **heredada** de la vigente.
  Condiciones:
  - La identidad nueva difiere de la aceptada **solo** en componentes de la lista blanca
    `CARRY_ALLOWED = {"settings.LLM_FALLBACK_MODEL"}`, una constante con su porqué en un comentario.
  - Cualquier otra diferencia rechaza la operación, nombrando el componente.
- El registro conserva el artefacto y el `sha256` de la evaluación original, y añade `carried_from`
  (la clave anterior), `carried_components` y `accepted_by`.
- **`accepted_by` es obligatorio y no tiene valor por defecto:** lo escribe la persona que ejecuta el
  comando. CC implementa y prueba el comando, pero **no lo ejecuta contra el `accepted.json` real**.
  Deja en el resumen la línea exacta para Salva.
- La puerta acepta una aceptación heredada igual que una directa.
- **Tests:**
  - Un `carry` con solo un componente permitido pasa.
  - Uno con cualquier otro componente distinto falla.
  - Uno sin `accepted_by` falla.
  - El gate, tras el `carry`, da `OPEN`.

## Tarea 2 — `catalog rekey`

- Re-clava las entradas cuya identidad difiere de la vigente **solo** en componentes de
  `CARRY_ALLOWED`. Es la misma constante, importada, no duplicada.
- Reescribe `validity_key` e `identity` de cada entrada y anota `rekeyed_from`. El texto, las citas y
  la aprobación no se tocan.
- Exige que la clave nueva esté aceptada en `accepted.json`. Si no lo está, se niega y dice que falta
  el `carry`.
- Lo ejecuta Salva **después** del `carry`. CC lo prueba contra una copia del catálogo y deja la línea
  exacta en el resumen.
- **Tests:**
  - Las 13 entradas de una copia quedan válidas.
  - Una entrada con otro componente distinto se niega a re-clavarse.
  - Sin aceptación, el comando se niega.

## Tarea 3 — Project en GitHub

Si `gh auth status` ya muestra el scope `project`, porque Salva ejecutó `gh auth refresh -s project`:
crear el Project «RAG-ECSS» en vista de tablero (Backlog · Ready · In progress · Review · Done), añadir
las 75 issues y activar la automatización por defecto. Si el scope sigue sin estar, no parar: se deja
anotado.

## Documentación

`corpus/RUNBOOK.md` gana una sección: qué hacer cuando un cambio solo toca un componente de la lista
blanca (`carry` y después `rekey`), y por qué cualquier otro cambio exige una evaluación nueva. En
`CLAUDE.md`, el principio en una línea.

## Entregables

- Commit en `s17-reorganizacion`, con `closes` sobre la issue de E4-14 si sigue abierta.
- `S17-decisions-3.md` con las dos líneas exactas para Salva y el estado del Project.
