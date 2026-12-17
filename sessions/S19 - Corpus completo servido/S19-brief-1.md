# S19 · Brief 1 — Troceo final e higiene (#15, #14)

**Rama:** `s19-corpus-servido`, desde `main` con S18 mergeada (contiene `64ebe73`). Un commit, con push.
**Coste LLM: 0 USD.** Sin embeber. **Issues:** cierra **#15** y **#14** si se cumplen las guardas.

## Objetivo

Dejar los chunks de los 202 documentos como se van a embeber. Se trabaja en `data/diagnostics/s19a`, con
`full_pass`; no se promueve nada. Referencia: `data/diagnostics/s18j` (67.195 chunks).

## Decisiones cerradas

**1 · Una sola ventana.** 512 tokens reales medidos sobre `embed_text` (cabecera y solape incluidos).
- Tokenizador: `tiktoken` con la codificación de `text-embedding-3-small`. Ya está en `uv.lock` como
  dependencia transitiva; pasa a directa. **Sin red:** el vocabulario se carga de un fichero local, porque
  los tests y el build la tienen bloqueada.
- `token_count` y `oversized` usan esa medida. `oversized` es verdadero en todo chunk que la supere, sea
  del tipo que sea.
- El contador cambia solo en `corpus/`. Los presupuestos de `app/` no se tocan.

**2 · Qué se parte y qué no.**
- Requisitos y términos de glosario: no se parten, como hoy.
- Secciones: igual que hoy, con la ventana nueva.
- Notas: se parten como las secciones cuando la superan (hoy salen enteras; la mayor tiene ~2.200 tokens).
- **Tablas: se corta entre filas, nunca dentro de una fila,** y sin solape. Una fila que sola supere la
  ventana sí se parte. La etiqueta por celda se queda. Si el parser tiene el título de la tabla, va en la
  cabecera de `embed_text` de **todos** sus trozos y no se añade al texto citable.

**3 · El `chunk_id` no cambia de esquema.** El TODO de `_requirement_id` se resuelve: el ordinal
posicional se queda, porque los juicios van por cláusula. Se quita el TODO.

**4 · Higiene (#15).**
- **«: » inicial** (111 chunks en `s18j`): se arregla donde nace, no recortando en el chunker.
- **Marcadores no citables** (guiones, `None`, `<<deleted…>>`): dejan de ser chunks en `chunk_all`. El
  predicado pasa ahí; el oráculo independiente sigue en la ingesta, que ahora debe descartar 0.
  `[deleted: …]` con texto y los marcadores de figura y de ecuación **no** son de esta clase y se quedan.
- **Autoridad en anexos informativos:** si el título del anexo dice `(informative)`, sus secciones son
  informativas. Antes de cambiar nada, lista los documentos y los chunks afectados.
- **Sin acción:** números de cláusula repetidos, marcadores de lista literales y «Nomenclature» de
  E-ST-70-41C. Sus TODO pasan a límite conocido en `ARCHITECTURE.md` §5.

**5 · Títulos de Q-ST-80C (#14, E1-07).** Una cláusula cuyo título no tiene letras ni cifras (el «.»)
toma como `section_title` el de su antecesor más cercano que sí tenga. Ese «.» tampoco entra en la
cabecera de `embed_text`.

## Guardas preregistradas

- **G0 · Contrato intacto:** `corpus/manifest.yaml`, `data/processed/`, la base, la huella
  `ab3fce8b5cb1a0d4` y `data/raw/` no cambian.
- **G1 · Conservación:** para cada documento, el texto fuente que entra en los chunks (sin solape) es el
  mismo que en `s18j`, salvo los marcadores y los «: » declarados. 0 fugas y 0 ids repetidos. Es igualdad,
  no una métrica de cobertura.
- **G2 · Ventana:** todo chunk por encima de 512 es un requisito o un término de glosario, y está marcado
  `oversized`.
- **G3 · Filas enteras:** ningún corte dentro de una fila, salvo las filas que solas superan la ventana.
  Da el recuento.
- **G4 · Evidencia del golden set:** las 683 citas siguen literales en su cláusula. En un solo chunk,
  al menos 670. Haz lo mismo con las citas de `graph_targets.json` y reporta las que se parten.
- **G5 · Títulos:** Q-ST-80C pasa de 0,42 a 0,98 o más de chunks con `section_title`; ningún otro
  documento baja.

Si una guarda falla: no iteres, di el porqué de cada caso y para.

## Además, medir sin reparar

- **Q-ST-70-40C:** por qué su cobertura contra el PDF es del 72 % (tablas, texto en imágenes, portada o
  pérdida real), con las tres cláusulas que más pierden. Decide el suelo de la puerta del brief 2.
- **Textos repetidos:** en `s18j` hay 2.113 chunks cuyo texto citable repite el de otro del mismo
  documento. Reparto por causa y 5 ejemplos.

## Entregables

- `S19-decisions-1.md`: las guardas con su resultado; antes y después por tipo de chunk (cuántos, tokens
  reales, por encima de 512); la lista de anexos que cambian de autoridad; las dos mediciones; y el coste
  de embeber con tokens reales.
- Sin UAT: el producto servido no cambia.
- `CHANGELOG.md`, `ARCHITECTURE.md` §5 y §7, `corpus/RUNBOOK.md` §9 (sus cifras y su nota de cobertura
  están caducadas). Las cifras de §0 no se mueven: siguen siendo las del corpus servido.
- Un commit (`feat: …`, `closes #15`, `closes #14`) y push.

## Qué NO hacer

- No embeber, no promover a `data/processed/`, no tocar el manifiesto ni la base.
- No cambiar el formato en que se aplanan las tablas.
- No tocar defaults de retrieval.
