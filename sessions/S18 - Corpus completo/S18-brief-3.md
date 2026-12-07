# S18 · Brief 3 — Fallos de verificación y estructura

**Rama:** `s18-corpus-completo`, sobre `a9f1d2a`. Un commit, con push. **Coste LLM declarado: 0 USD.**
Sin red. **Issues:** avanza #14; no la cierra.

## Objetivo

Reparar en el parser los defectos que el diagnóstico del brief 1 (`S18-decisions-1.md` §4–§5) encontró
en los documentos con Word, y dejar escrito cuáles vienen del fuente y no se reparan. Cada reparación
declara qué documentos puede cambiar, y nada fuera de esa lista se mueve.

## Tarea 0 — Remate del diagnóstico

En `full_pass`, `documents.csv` gana la columna `requirements` (todos los requisitos parseados) junto
a `requirements_with_id`, y el informe las nombra a las dos. El brief 2 se escribió leyendo la segunda
como si fuera la primera. Con test.

## Tareas, en orden

Cada tarea empieza diagnosticando la causa. Si es del **fuente** (el documento es así), no se repara:
se documenta con un ejemplo. Si es del **parser**, se repara con su test (fixture mínima, sin `data/`).

1. **E-HB-10-12A** sale con 0 secciones, 0 chunks y 67 tablas descartadas, y verifica «OK». Se busca la
   causa y, sea cual sea, **`verify_parser` gana un fallo duro: un documento con 0 chunks citables
   no pasa**. Si recuperar el contenido exige un camino nuevo para documentos de solo tablas, no se
   implementa: se describe y se para esa tarea.
2. **REC3, tablas perdidas** (E-ST-50-05C Rev.2: 20 parseadas frente a 22 en el DOCX; y el otro
   documento con REC3). Se busca dónde se pierden y se reparan si caben en el camino de tablas actual.
3. **REC2** (5 documentos, número de anexos distinto del crudo) **e INV3** (I-ST-30-10C, anexos
   `B, C, D`). Se clasifican fuente frente a parser. REC2 o INV3 que vengan del fuente bajan a aviso,
   con la regla escrita en el verificador, no por documento.
4. **Secciones vacías y numeración.** Se clasifican fuente frente a parser, empezando por los máximos:
   vacías en Q-HB-80-02 Part 2A (53, está en el corpus vivo), Q-HB-80-04A (29, vivo) y E-HB-32-23A Rev.1
   (14); numeración en E-HB-20-05A (17), E-ST-34C (10) y E-ST-50-53C (8). Se reparan las causas del
   parser. Las del fuente (títulos sin cuerpo, saltos de numeración) se dejan escritas.
5. **ECSS-Q-ST-60-13C** no tiene ningún requisito porque no usa `require:*`. Se mira qué documento es
   y cómo marca su contenido normativo. **Solo diagnóstico:** si hace falta reconocer otro marcado,
   se describe y no se implementa.

## Guardas preregistradas

- **G1 · Contrato intacto:** `corpus/manifest.yaml`, `data/processed/`, la base y la
  `input_fingerprint` `ab3fce8b5cb1a0d4` siguen sin cambios. La medición va con `full_pass --out
  data/diagnostics/s18b` y se compara con `s18`.
- **G2 · Solo cambia lo declarado:** antes de cada reparación, decisions anota la lista de documentos
  que puede cambiar. Al final, cualquier chunk que cambie (hash por chunk) en un documento que no está
  en esa lista hace parar.
- **G3 · Sin pérdida de contenido:** en ningún documento baja el total de caracteres citables respecto
  a `s18`, salvo que una reparación lo declare y explique (por ejemplo, texto duplicado eliminado).
- **G4 · Los 26 vivos:** para cada uno de ellos que cambie, decisions explica el diff (chunks añadidos,
  quitados o modificados, con un ejemplo). Es un anticipo del re-embebido de S19, no una parada.

## Entregables

- `S18-decisions-3.md`: por tarea, causa (fuente o parser), qué se reparó, documentos cambiados y
  antes y después (secciones, chunks, fallos de verificación). Tabla final de clases de fallo en `s18b`
  frente a `s18`. Resultado de cada guarda.
- Sin UAT: el producto servido no cambia.
- `CHANGELOG.md`; `corpus/RUNBOOK.md` por el fallo duro nuevo del verificador. `ARCHITECTURE.md` §0 no
  cambia (el corpus vivo es el mismo).
- Un commit (`fix: …`, `refs #14`), push de la rama.

## Qué NO hacer

- No promover nada a `data/processed/` ni embeber.
- No tocar el tope de 512 tokens ni el troceo de tablas (S19, con #15).
- No implementar la letra de requisito (#77, `watch`).
- No empezar la ruta PDF (brief 4).
