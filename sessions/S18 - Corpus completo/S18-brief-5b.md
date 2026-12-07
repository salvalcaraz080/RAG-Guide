# S18 · Brief 5b — Remate del 5: tachado marcado y G2 por shingles distintos

**Rama:** `s18-corpus-completo`, sobre `5db1cf9`, con el árbol de trabajo del brief 5 **sin commitear**. Un
commit, con push, que recoge el 5 y este remate. **Coste LLM: 0 USD.** Sin red. **Issues:** `refs #14`.

## Veredicto del brief 5

- **Diagnóstico:** `ok`. La «alarma inversa» era la linealización de tablas, no texto ausente.
- **H3 y `w:moveFrom`:** se aceptan tal como están.
- **P1:** no hace falta tocar producción antes de S19. Q-ST-80C sirve el «Expected output» duplicado
  en 21 requisitos, que es contenido correcto repetido. M-ST-40C L.6 sirve definiciones tachadas. No
  hay URL a terceros y S19 re-embebe todo. Queda registrado como fuga conocida en el consolidado.
- **G2 falla por cómo estaba escrita**, no por pérdida de contenido. La reescribe el chat, abajo.

## Tarea 1 — Tachado: marcar, no quitar

Cambia la reparación H2 del tachado, tanto en párrafo entero como en una parte:

- **Todo fragmento tachado** (`w:strike` o `w:dstrike`), sea el párrafo entero o una parte, se emite
  como `[deleted: <texto>]`, uniendo los fragmentos tachados contiguos. Se sustituye la regla de
  «párrafo entero tachado se lee como vacío» y deja de conservarse sin marca el tachado parcial.
- **Por qué:** en las adopciones de CCSDS (E-AS, U-AS), el tachado *es* el contenido, porque indica qué
  se elimina del estándar original. Quitarlo pierde esa información; servirlo sin marca lo presenta
  como texto vigente.
- El subrayado (texto añadido en las adopciones) no se marca: es texto vigente.
- `w:moveFrom` y `w:delText` siguen excluyéndose. Son control de cambios, no tachado editorial.

Con test (párrafo entero, parcial y fragmentos contiguos).

## Tarea 2 — G2 reescrita (decisión del chat)

**G2′:** en cada documento reparado, el **conjunto de shingles distintos** del PDF presentes en los
chunks no baja más de 0,5 puntos frente a `s18c`. Quitar una copia duplicada no cuenta como pérdida.
Se añade al oráculo como medida (`pdf_in_chunks_distinct`) sin tocar los parámetros de la §0 de
decisions-4.

## Tarea 3 — Medición y cierre

`full_pass --out data/diagnostics/s18e` frente a `s18c`.

- **G0:** contrato intacto, incluido el hash combinado de `data/raw/` (`56ff8ec276255598`), que esta
  vez sí se recalcula.
- **G1:** solo cambia lo declarado (los 53 del brief 5). Si el tachado parcial marca documentos
  nuevos, se declaran antes de medir, con el barrido de los 171.
- **G2′:** sobre todos los documentos que cambian. Si falla, se para y se reporta, sin iterar.

## Entregables

- `S18-decisions-5b.md`: documentos con tachado (entero y parcial) y número de marcas; G0, G1 y G2′;
  el oráculo antes y después en los documentos tachados; los vivos que cambian.
- `CHANGELOG.md` (brief 5 y 5b). Un commit (`fix: …`, `refs #14`), push.
