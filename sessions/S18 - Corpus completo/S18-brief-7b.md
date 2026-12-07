# S18 · Brief 7b — Remate del 7: recorte del oráculo y bibliografías en las dos rutas

**Rama:** `s18-corpus-completo`, sobre `81f8b92`, con el árbol de trabajo del brief 7 sin commitear. Un
commit, con push, que recoge el 7 y este remate. **Coste LLM: 0 USD.** Sin red.

## Veredicto del brief 7

`ok`, salvo lo que corrige este remate.

- **Aceptadas** las decisiones 2 a 8 de CC: el outline completado con los títulos del texto, el
  fallback a títulos, la reanudación en las partes, los requisitos solo desde la sección 4, la limpieza
  de los ids pegados, `corpus/pdf_lines.py` y `structural_failures`, y `pypdf` + `cryptography` en
  producción.
- **Aceptados como límites conocidos**, que van a `ARCHITECTURE.md` §5:
  - los 33 marcadores de E-HB-32-22A sin texto, cuyas cláusulas se funden con la anterior;
  - el requisito de E-ST-60-10C 4.2.4.2.1 que queda como prosa;
  - las ecuaciones y tablas de la ruta PDF como texto corrido;
  - E-HB-32-20 Part 8A con 2 cláusulas.
- **G1:** el cambio de `corpus_version` en todos los chunks es esperado.
- **No se acepta la decisión 1** (bibliografías citadas en la ruta PDF). Se corrige abajo.

## Tarea 1 — Recorte de portada del oráculo (opción (a) de G2)

El inicio del cuerpo es la primera línea, después del índice, que sea un título de primer nivel numerado
`1` seguido de texto (`1 Scope`, `1 Scope and objectives`, `1 Introduction`…), sin puntos guía. Ya no
depende de la palabra «Scope». Con test. Se repite la medida de cobertura de los 202. Los 5 documentos
Word sin recorte del brief 4 (E-ST-70-01C, Q-ST-70-16C, E-HB-20-01A, E-HB-50A, E-HB-60A) se reportan
antes y después.

## Tarea 2 — Bibliografías: una sola regla para Word y PDF

Citar una bibliografía bajo la cláusula anterior es una atribución falsa, peor que excluirla. La
cobertura bajaba porque el oráculo contaba como perdido un texto excluido a propósito, y eso se
corrige en el oráculo.

1. **Regla común** a las dos rutas, por título de sección, numerada o no:
   - en cualquier documento, «Bibliography»;
   - **solo en handbooks**, también «References» y «List of references».

   Nunca «Normative references» ni el §2 de un estándar. Se excluyen con motivo `bibliography`, con sus
   subsecciones.
2. **Ruta PDF:** un título sin número de esas formas abre sección, aunque no esté en el outline. Así su
   texto deja de caer en la cláusula anterior.
3. **Oráculo:** el texto del PDF que cae dentro de una sección excluida por `bibliography` sale del
   denominador, en las dos rutas. La guarda mide lo que pierde el adaptador, no lo que se excluye por
   diseño.
4. **Declaración previa:** barrido de los 171 Word con la regla nueva («References» en handbooks).
   Solo pueden cambiar los documentos de esa lista.

## Guardas

- **G0:** contrato intacto, con el hash de `data/raw/` `109c7553295b5fa2`.
- **G1:** en los 171 Word, chunks idénticos a `s18g` salvo los documentos de la lista de la Tarea 2.4.
  En esos, la diferencia es **solo** la sección de referencias excluida.
- **G2:** cobertura de al menos el 95 % en los 31 PDF, con el recorte y el denominador nuevos.
- **G3:** ningún chunk de los 202 contiene una lista de referencias bibliográficas atribuida a otra
  cláusula. Se comprueba por barrido: se buscan chunks cuyo texto empiece por un patrón de referencia
  (`[n]`, `Author, A.`, año entre paréntesis en serie) y se revisan a mano 10 al azar. Lo que aparezca
  se reporta.

Si una guarda falla, se para.

## Cierre

- `S18-decisions-7.md` actualizado:
  - el recorte nuevo, con la tabla de cobertura de los 31 y de los 5 Word;
  - las secciones excluidas por la regla, por documento y ruta;
  - G0 a G3;
  - los totales de los 202, recalculados.
- `CHANGELOG.md`, `ARCHITECTURE.md` §5 (regla de bibliografía y límites de la ruta PDF) y
  `corpus/RUNBOOK.md`.
- Commit (`feat: adaptador PDF para los 31 documentos sin Word…`, `closes #13`, `refs #14`), push.
- Después de este commit **no hay más briefs en S18**. El chat consolida y abre la PR.

## Decisión del chat tras la parada de G3 (2026-12-05)

**Se aceptan los 6 añadidos y desvíos** de CC (§1 de decisions-7): «References» sin número solo si le
sigue `[n`, «Annex X» reconocido por su `X.1`, números de página fuera antes de unir líneas, recorte
anclado al capítulo 1 del índice, cierre de la bibliografía en el oráculo y limpieza de ids en
`pdf_lines.py`. Se hicieron antes de la pasada que juzga, que era lo pedido.

**G3 → opción (a), y es la última iteración de este brief:**

1. **Título con coletilla:** un título de sección (numerado o no) que **empieza** por «Bibliography» o
   por «References» y sigue con texto (`Bibliography metalic materials`, `References composite
   materials`) entra en la regla. En los handbooks aplica a las dos palabras; en los estándares, solo a
   «Bibliography». Se mantiene la condición de 7b.1: si es «References» sin número, la siguiente línea
   tiene que ser una entrada `[n`.
2. **Word, párrafo «Bibliography» que hace de título:** un párrafo cuyo texto es exactamente
   «Bibliography», dentro de un anexo o al final del documento, abre la exclusión hasta el siguiente
   título de cualquier nivel. Es el caso de E-ST-10-04C Rev.1 K.
3. **Dos defectos del oráculo**, que no afectan al parser y se arreglan en este mismo paso:
   - Q-ST-40-12C: la limpieza de números de página borra el «1» de «1 Scope»;
   - E-HB-10-12A: los títulos con punto tras el número («3.7. References») no se reconocen.

**Guarda G3′ preregistrada:** después de la pasada, los únicos chunks con una lista de referencias
mal atribuida que se toleran son los 4 residuales ya conocidos: los 3 de Q-HB-30-03A (título al revés
en la capa de texto) y el de E-HB-32-22A F (subtítulos no detectados). Quedan como límite en
`ARCHITECTURE.md` §5. Si aparece **cualquier otro**, CC no itera: lo anota como límite conocido con su
documento y cláusula, abre una issue `watch` con la lista y **commitea igualmente**. No habrá otra
pasada por bibliografías en S18.

G0 a G2 se repiten igual. Los dos documentos Word cuya cobertura bajaba (Q-ST-40-12C y E-HB-10-12A)
tienen que volver como mínimo a su valor de `s18f`.

Cierre como en el brief: commit (`closes #13`, `refs #14`) y push.
