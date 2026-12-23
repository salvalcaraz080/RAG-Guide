# Issues nuevas — segunda tanda (2026-12-23)

Las abre CC con `gh issue create`, una por bloque, con su milestone y etiquetas. Si una etiqueta no
existe, se crea.

---

## 1 · Redefinir CORE: un núcleo de evaluación por área

**Milestone:** F2. **Etiquetas:** `evaluation`. **Relacionada:** #97. **Aprobada por Salva (2026-12-23).**

«CORE» significa software en el tier del manifiesto y en el estrato de la evaluación. Con 202 documentos,
«sin regresión en el CORE» solo dice algo de software. Dato: la revisión a ciegas del catálogo aprobó 6 de
13 respuestas de software y 4 de 14 de los dominios nuevos.

**Qué se pide:**
- definir áreas (las del catálogo son el punto de partida) y qué documentos son núcleo de cada una;
- informar recall, precisión y abstención por área, y decir en cuáles la muestra es demasiado pequeña;
- decidir qué usos del tier actual cambian. La severidad de `corpus/report.py` también sale de él.

**Criterio de cierre:** la evaluación informa por área y la guarda de regresión se aplica en cada una con
muestra suficiente.

---

## 2 · Detectar cada semana las publicaciones de ECSS

**Milestone:** F2. **Etiquetas:** `corpus`. **Depende de:** #8. **Aprobada por Salva (2026-12-23).**

`corpus.update` incorpora una revisión, pero alguien tiene que enterarse de que existe.

**Propuesta:** una GitHub Action semanal (`schedule` + `workflow_dispatch`) que lee los índices de
ecss.nl, los compara con `corpus/manifest.yaml` (está en git; `data/` no) y abre o actualiza **una** issue
con lo nuevo, lo sustituido y lo retirado.
- Solo avisa. No descarga documentos, no ejecuta `corpus.update` y no toca la base.
- Solo lee los índices, con pausa entre peticiones.
- Si el scrape falla o devuelve muchos menos documentos de lo esperado, el job falla. Nunca informa de
  «202 retirados».
- Permisos: `contents: read`, `issues: write`.

**A comprobar primero:** que Actions ejecuta jobs (#8) y que ecss.nl responde a los runners de GitHub. Si
no, la misma comprobación como tarea programada en local.

**Criterio de cierre:** una ejecución sin cambios no abre nada, y una con un manifiesto de prueba en
Q-ST-80C Rev.1 abre la issue que nombra Rev.2.

---

## 3 · Las tablas citadas no dicen qué tabla son

**Milestone:** F2. **Etiquetas:** `ux`, `corpus`. **Relacionadas:** #87, #93, #96. **Reportada por Salva en UAT.**

**Caso:** «What yield and ultimate factors of safety apply to metallic structural parts…» (q33, catálogo).
La respuesta cita «…shall be selected from Table 4-3» y la tarjeta de E-ST-32-10C §4.3.2.1 enseña dos
bloques de tabla sin nombre.

**Causa, comprobada en los artefactos:** no son dos tablas. Es **una sola, la 4-3, partida en dos trozos**
(`::t0` y `::t1`) por la ventana de 512 tokens. Además:
- el pie («Table 4-3: Factors of safety…») es un chunk aparte (`::s0`);
- la tarjeta ordena los chunks por rango, así que entre los dos trozos quedan requisitos y el pie;
- el segundo trozo no repite la cabecera (FOSY | FOSU | …), y sus valores quedan sin columna.

**Alcance:** 5.148 de los 5.184 chunks de tabla no llevan «Table N» en su texto. 836 de las 2.234 cláusulas
con tabla enseñan más de un trozo; en 232 de ellas es una única tabla partida.

**Parte A · Presentación (no mueve huella ni clave).** Metadata lateral por chunk de tabla, como la página:
etiqueta, pie, y trozo i de n. En la tarjeta: rótulo «Table 4-3 — Factors of safety… (part 1 of 2)», los
trozos juntos y en orden, y la cabecera repetida en los siguientes.
- La etiqueta sale del pie del documento, y solo si la correspondencia es segura. Hoy, 1.060 de las 2.234
  cláusulas tienen tantos pies detectados como tablas; 1.114 no tienen ninguno detectado y 60 no cuadran.
  Hay que ver por qué antes de fijar la regla. Sin certeza, sin rótulo.
- `table_labels` numera contando, y se validó con 43 etiquetas del corpus de 26. Contrastarlo con los pies
  de los 202 antes de usarlo como respaldo.

**Parte B · El pie dentro del chunk de tabla.** Ayudaría al retrieval y al modelo, pero cambia `embed_text`,
mueve la huella y exige evaluación. Va junto con #87, #93 y #96, en un solo re-embebido, si se decide.

**Aparte, en la misma tabla:** la fila «Man-rated S/C / Launch / On Orbit» se aplana en «1,25 / 1,1 | 1,4 /
1,5 | …» y no se distingue qué valor es de lanzamiento y cuál de órbita. Medir cuántas tablas con varias
líneas por celda tienen este problema.

**Criterio de cierre (parte A):** en q33 el lector ve una sola Table 4-3, rotulada y en orden. Muestra a
ciegas de rótulos contra el PDF oficial, con la tolerancia fijada en el brief.

---

## 4 · Avisar cuando se pregunta por una revisión que no es la vigente

**Milestone:** F2. **Etiquetas:** `ux`, `retrieval`. **Aprobada por Salva (2026-12-23).**

El corpus solo tiene la revisión vigente de cada documento. Si la pregunta nombra otra («Q-ST-80C Rev.1»),
el sistema parece ignorar el sufijo y responder con la vigente sin decirlo. Visto leyendo el código
(`references.py` quita `Rev.N` al normalizar; `routing.py` lo admite como sufijo sin usarlo); **no está
probado en ejecución: reproducirlo es el primer paso.**

Importa porque un contrato fija la revisión aplicable y la numeración cambia: 144 de las 186 cláusulas
juzgadas de Q-ST-80C Rev.2 no existen en la Rev.1 (S20, D4).

**Qué se pide:** detectar en código la revisión nombrada, compararla con la activa y, si no coincide,
mostrar un aviso junto a la respuesta: «You asked about Rev.1. This answer uses Rev.2 (30 April 2025), the
revision in force», con enlace a la página de la revisión pedida si `document_revisions` la conoce.
- Fuera del prompt y del esquema de salida: la clave aceptada no se mueve.
- Si la revisión nombrada no se conoce, el aviso lo dice y no afirma que exista.
- `document_revisions` solo tiene las activas y las que sustituya una actualización. Decidir si se cargan
  del inventario las sustituidas (solo metadatos).

**Criterio de cierre:** aviso con Rev.1, sin aviso con Rev.2 ni sin revisión, y tests de los tres casos.

---

## 5 · Consultar una revisión sustituida

**Milestone:** F4. **Etiquetas:** `watch`, `corpus`. **Aprobada por Salva (2026-12-23).**

Poder elegir la revisión aplicable a un proyecto y recibir respuestas y citas de esa revisión. Obliga a
indexar las sustituidas y a filtrar por revisión en cada consulta y en las referencias cruzadas. S20 decidió
una sola revisión activa por documento.

**Gatillo:** un usuario o cliente que trabaje con una revisión fijada por contrato, o que ESA lo pida.

**Ya hecho que lo facilita:** historial de revisiones, caché de vectores por contenido y `corpus.update`.
