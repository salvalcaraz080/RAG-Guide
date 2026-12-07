# S18 · Brief 6b — Remate del 6: G4 normalizada, ecuación 1 de G3 y commit

**Rama:** `s18-corpus-completo`, sobre `e5adfe3`, con el árbol de trabajo del brief 6 sin commitear. Un
commit, con push, que recoge el 6 y este remate. **Coste LLM: 0 USD.** Sin red.

## Veredicto del brief 6

`ok`, salvo los dos puntos de abajo.

- **G4:** se elige la **opción (a)**. El oráculo ignora el cuerpo de las ecuaciones `$…$`/`$$…$$`. Es una
  regla de normalización y no toca la §0 de decisions-4. El fallo es del chat: el brief ya decía que el
  LaTeX no tenía por qué coincidir con el PDF, y la guarda no lo recogía.
- **Hash de `data/raw/`:** se adopta el de CC: SHA-256 de las líneas `sha256 *<nombre>` ordenadas. Se
  documenta en `corpus/RUNBOOK.md` como el hash de referencia, con un comando que lo reproduzca. Valor
  de partida: `109c7553295b5fa2` (2-dic). El de los briefs 4 y 5b queda sin uso.
- **Los tres añadidos de CC** (§1 de decisions-6): aceptados. Se mencionan en `ARCHITECTURE.md` §5 si
  describen el texto citable.
- **Ecuación 4 de G3** (el DOCX dice 1,54 y el PDF 1,53): no es fallo del conversor. Queda como `watch`
  en **#80**.

## Tarea 1 — Ecuación 1 de G3

E-ST-70-41C A.1.1: se emite `${∙b}_{1}{b}_{2}...{b}_{p-1}$` y el PDF parece mostrar `b₀ b₁ b₂ …`. Se
compara con el **XML OMML del DOCX**, no con la captura:

- Si el OMML tiene el término `b₀` y el conversor lo pierde, es un defecto del conversor. Se repara con
  test, se rehace `s18f` y se repiten G1 a G4. Si alguna guarda falla, se para.
- Si el OMML ya no lo tiene, es del fuente: se anota el veredicto «equivalente al DOCX», con la misma
  nota que la ecuación 4.

## Tarea 2 — G4 normalizada y cierre

- Se rehace **G4** con la regla de normalización. Si baja algún documento que no sea de bibliografía,
  se para.
- Se actualiza `S18-decisions-6.md` con el resultado de G4 y de la ecuación 1.
- Commit (`feat: ecuaciones OMML a LaTeX, figuras con marcador y fichero, y bibliografías fuera del
  texto citable`, `closes #78`, `refs #14`), push.

## Decisión del chat tras la parada de G4 (2026-12-04)

**Opción (a).** Se acepta la bajada de −0,0001 en Q-ST-70-16C: 3 shingles de 16.323. El pie
«(courtesy ArianeGroup)» sigue en el chunk; el oráculo quita el marcador entero y el pie va dentro.
Es una limitación conocida de la regla de normalización, no pérdida de texto del parser, y queda escrita
en `S18-decisions-6.md` como tal. La regla de normalización no cambia (la opción (b) ya se midió y
empeora 6 documentos).

Ecuación 1 de G3: equivalente al DOCX, con la misma nota que #80. Se cierra:
- commit de 6 + 6b (`feat: ecuaciones OMML a LaTeX, figuras con marcador y fichero, y bibliografías
  fuera del texto citable`, `closes #78`, `refs #14`), push;
- después, el brief 7 parte de ese commit.
