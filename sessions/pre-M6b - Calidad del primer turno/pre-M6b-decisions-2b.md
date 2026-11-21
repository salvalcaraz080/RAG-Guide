# pre-M6b — Decisiones del brief 2b: remates de composición

> **Sin coste.** No hubo llamadas a ningún modelo: todo se reaplica sobre lo guardado y el catálogo
> se recompone igual que en el brief 2. UAT en `pre-M6b-uat-2b.md`.

---

## 1. Hecho

- **E1, texto del rechazo.** `composition.REFUSAL_TEXT["out_of_material"]` dice ahora «I could not
  find this in the passages retrieved for this question.».
- **E2, remisión duplicada.** Afecta a un hueco `delegated` cuya cita ya está servida como
  afirmación. La regla vive en `refinement.py`:
  - una afirmación marca alguno de los refs del hueco;
  - su texto servido (más la cita aparte si se muestra) tiene al menos la mitad de las palabras de
    contenido de la cita del hueco. Es la medida de D4.

  Ese hueco lleva `ServedGap.repeated = true` y no se pinta. Sigue en `gaps`, en `not_found` y en
  `delegated_to_indexed`.
- **E3, encabezado de la remisión.** Dice «↪️ The standard delegates this to another indexed ECSS
  document:», sin ramificar por tipo de documento.
- **Catálogo.** `scripts.catalog recompose` y `check`: la clave sigue siendo `4abad3bb389984b9`, con
  9 entradas válidas. **Ningún texto del catálogo cambia**, porque ninguna de las 9 tiene remisión
  dentro del corpus ni es un rechazo. El diff solo añade `repeated: false` a sus huecos.
- **Tests.**
  - En `test_refinement.py`: rechazo releído y recompuesto; remisión oculta solo con el mismo
    `[n]`.
  - En el front: un hueco oculto no cuenta como aspecto no cubierto.
  - Se reescribieron dos valores fijados que cambian por diseño:
    - el hash del esquema de `QueryResponse` (campo nuevo);
    - el hash del quinto mensaje de `test_history_equivalence`, que es un turno de rechazo guardado,
      cuyo texto cambia con E1.

### Lo que el brief no fijaba y decidí

- **E2 solo para `delegated`.** Es lo que el brief nombra. Un `premise_contradicted` cuya cita
  repita una afirmación no se oculta: no hubo ningún caso en las 26.
- **Línea de estado del front.** Ahora «N aspects not covered» no cuenta los huecos ocultos.
  - Sin ese cambio, q22 diría «2 aspects not covered» y mostraría un solo bloque.
  - El estado sigue siendo `partial`: el hueco sigue en `not_found`, como pide el brief.
- **Releer un rechazo guardado.** La razón no se guarda aparte, así que `stored_answer` la lee del
  texto servido: lo que sigue a la primera frase del primer bloque. Las dos frases de rechazo son
  de una sola frase. Sin esto no se podía recomponer el rechazo de la UAT.

### Arreglo de un fallo mío del brief 2

`test_uat_records` fallaba con los artefactos presentes.

- **Causa:** el registro `M6b-2-catalog` apuntaba a `examples`, que no es una respuesta.
- **Por qué no se vio:** en el brief 2, la suite corrió antes de añadir los registros.
- **Arreglo:** el registro apunta ahora a la q02 servida desde el catálogo, que es lo que el caso
  juzga. Está corregido también en `scripts/pre_m6b_uat_2.py`.

---

## 2. Medida

Sobre las 26 candidatas, comparadas con su recomposición del brief 2:

- **Cambia el texto de tres:**
  - q12 y q16, por el encabezado;
  - q22, porque la remisión duplicada ya no se pinta: el único hueco `repeated` de las 26.
- **Citas y estado:** idénticos.
- **Detectores:** P1 25, P1 (template) 16, P2 12 y P2 (`in_corpus_not_injected`) 4, sin cambio.
  P3, P5 y P6 siguen a 0.

Ninguna de las 26 es un rechazo, así que E1 no mueve ninguna candidata.

---

## 3. Parado y pendiente

- **La insignia del rechazo en el front dice «Not in the standards».** Es la misma afirmación sobre
  el corpus que E1 retira del texto, y se ve justo encima (captura `refusal`). Es un cambio del
  front que el brief no cubre. Decisión del chat.
- **Brief 4**, sin cambios respecto al brief 2.
- **Merge a `main`:** lo hace Salva.
