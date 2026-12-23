# S20 — Versiones y fuente oficial (F1 del roadmap, cierre)

**Fase:** F1, puntos 4 (#16) y 5 (#17). **Objetivo:** cuando ECSS publique una revisión, el sistema la
incorpora sin reconstruir todo, y cada cita lleva al documento oficial.

**Estado final demostrable:**
1. Una revisión real (Q-ST-80C Rev.1 → Rev.2) entra por el camino incremental: solo se re-embebe ese
   documento y la base final es igual a la de una reconstrucción completa.
2. Una respuesta muestra, en cada cita, el enlace a la página de ecss.nl de la revisión citada.
3. La portada vuelve a ofrecer preguntas de ejemplo sobre los 202 (#88).

Con el punto 1 se cumple el último criterio de salida de F1.

## Medida de cumplimiento

- **Igualdad incremental = completa:** misma huella, mismos `chunk_id`, mismo texto y mismos vectores
  que una reconstrucción desde cero con el mismo manifiesto.
- **Coste del incremental:** llamadas de embedding = chunks nuevos o cambiados del documento
  actualizado, y 0 para el resto.
- **Puerta `OPEN`** al cerrar la sesión, con la clave aceptada `9448c8a6b0a3a863` o una nueva
  aceptada por Salva.
- Catálogo con al menos 10 ejemplos válidos con la clave vigente.

## Lo que se comprobó al planificar

1. **El inventario ya trae la URL de la página de cada revisión** (`url` en
   `data/inventory/ecss_inventory_full.csv`), también para las sustituidas. #17 no necesita scrapear
   nada nuevo para el enlace.
2. **Las sustituidas no traen `docx_url` ni `pdf_url`** en el inventario, pero ecss.nl sí las sirve: la
   página de Q-ST-80C Rev.1 enlaza su `.docx` y su `.pdf` (comprobado el 2026-12-20). El hueco es del
   scraper.
3. **`chunk_id` no lleva revisión y termina en un sufijo posicional**, y `documents` tiene clave
   `canonical_doc_id`. Una revisión nueva pisa las filas de la anterior por clave natural, y las que
   sobran no se borran (ARCHITECTURE §5, «Idempotente por clave natural»). Eso es lo que arregla la
   reconciliación por presencia.
4. **`corpus_version` no distingue dos revisiones** del mismo `ecss_number`
   (`{fecha}.{digest de doc_id}`). Con la revisión dentro del `doc_id` (`ECSS-Q-ST-80C Rev.2`) sí cambia.
   Se comprueba en el brief 1.
5. El árbol de trabajo de RAG-ECSS tiene 4 ficheros sin commitear en la rama de S19 (ejemplos de uso
   con `<name>` en lugar de rutas de S18). Entran en el primer commit de S20.

## Decisiones

- **Una revisión activa por documento canónico.** `documents` y `chunks` guardan solo la vigente. Las
  anteriores quedan en una tabla de historial (revisión, estado, fecha, URL, sustituida por y cuándo),
  sin chunks. Las citas guardadas (`request_log`, feedback, catálogo) siguen resolviendo su revisión.
  *Alternativa descartada:* conservar los chunks sustituidos y filtrar en cada consulta; duplica el
  corpus para un caso de uso que nadie ha pedido todavía. *Gatillo para reabrirlo:* un usuario que
  trabaja contra una revisión fijada por contrato. Es real en el sector y es candidato a F4 (modelo de
  motor).
- **Caché de vectores por `sha256(embed_text)` + modelo + dimensiones.** Se siembra con los 69.158
  vectores actuales, sin llamadas. Sustituye a «re-embeber si cambia la huella del stage».
- **La carga reconcilia por presencia, por documento y en una transacción:** inserta, actualiza y
  **borra** lo que no está en el artefacto. Un documento que sale del manifiesto pasa al historial.
- **El incremental se prueba en una base de trabajo, nunca en la servida.** La pila sigue sirviendo
  `rag_ecss_202` con la puerta `OPEN` durante toda la sesión.
- **El enlace va a la página de la revisión en ecss.nl, no al PDF.** La página es estable, lleva al
  usuario a los términos de la licencia y no cambia si ECSS reemplaza el fichero. El número de página, de
  cualquier documento, **solo si la cabecera de la cláusula aparece en esa página del PDF oficial**
  (`data/pdf_text/` tiene el texto por página de los 202). Nunca un número estimado. (Corregido en el
  brief 3: el plan lo limitaba a los 31 que vienen de PDF.)
- **El enlace se añade en código, después de la verificación.** No toca el prompt ni la salida del
  modelo: la clave de salida no debe moverse con #17. Es una guarda del brief 3.
- **El catálogo va el último.** Si algo de S20 moviera la clave de salida, un catálogo regenerado antes
  caducaría.

## Decisión (antes abierta): qué exige una actualización incremental a la evaluación

Una actualización cambia la huella y cierra la puerta. Dos opciones:
- **(a)** evaluación completa nueva en cada actualización;
- **(b)** evaluación acotada: se re-ejecutan solo las consultas cuyo contexto entregado cambia, y para
  el resto se comprueba que el retrieval no se ha movido.

El coste de generación es pequeño en los dos casos (51 × 3 × ~0,003 USD). Lo caro es el juicio: los
pares nuevos sin juzgar y las citas del golden set que haya que remapear. **El brief 2 mide con la
revisión real:** cuántas de las 51 consultas cambian su conjunto de cláusulas entregadas al pasar de
Rev.1 a Rev.2, cuántos pares nuevos quedan sin juicio y cuántas citas del golden set dejan de casar.

**Regla preregistrada:** si cambia el contexto de ≤ 1/3 de las consultas, se adopta (b), con un
registro de aceptación derivado que nombra la aceptación de la que parte y las consultas re-ejecutadas.
Lo escribe Salva, como siempre. Por encima de 1/3, (a). El umbral sale de que con más de un tercio
re-ejecutado la evaluación acotada deja de ahorrar juicio.

**Decidido el 2026-12-22, con la medida del brief 2** (Q-ST-80C Rev.1 → Rev.2, estado A frente a la servida):
D1 = 22 de 51 consultas cambian de contexto (22 de las 29 del CORE y 0 de las otras 22); D2 = 43 pares
nuevos sin juicio; D3 = 26 de 173 citas de evidencia no casan; D4 = 144 de 186 cláusulas juzgadas no
existen en Rev.1.
- **Se adopta la regla tal como se preregistró**, y se aplica en cada actualización: D1 se mide siempre
  (cuesta 0) y decide. Con ≤ 1/3 de consultas cambiadas, evaluación acotada; con más, completa.
- **Una revisión de un documento del CORE cae en evaluación completa**, y además necesita anotación
  nueva. El 77 % de sus cláusulas juzgadas cambian de número (D4), y un juicio anclado a
  (documento, cláusula) sobrevive a un re-troceo pero no a una renumeración. Para esos juicios no hay
  remapeo mecánico: se vuelven a anotar.
- Un documento fuera del CORE tocaría 0 de las 22 consultas restantes en este caso: ahí la evaluación
  acotada es la norma.

Para la prueba de S20 la respuesta ya se conoce: la base final es igual a la servida, así que la
evaluación aceptada sigue valiendo sin re-ejecutar nada. La medida sirve para la siguiente revisión
real, la que publique ECSS.

**Estado de F1 (2026-12-22):** con el brief 2c se cumple el último criterio de salida. Una revisión
real entra por el camino incremental, paga 0 peticiones y deja la base igual a una reconstrucción
completa. F1 queda cerrada en contenido; falta el punto 5 (#17), que es el brief 3.

**Guarda de retrieval entre dos estados, forma final:** ninguna consulta cambia sus cláusulas
entregadas más allá de la variación observada entre corridas de un mismo estado. La versión del 2c
añadía «ningún chunk cambiado en ningún contexto», y era otra mala formulación: un chunk cambiado puede
seguir entregándose igual (`q31`, `#C::t6`). Se mantiene hasta que exista #92.

## Briefs previstos

| # | Qué | Issues | Coste |
|---|---|---|---|
| 1 ✓ `443c612` (`ok`; P1 0 peticiones, P2 igual a la servida, P3 exacta; `update` parsea todo: 50 min) | **Versiones:** historial de revisiones, caché de vectores, carga que reconcilia por presencia y comando de actualización incremental. Se prueba reconstruyendo la servida desde la caché | #16 (parcial) | 0 USD |
| 2 (`71d80bd`, `partial`: parado en el paso A por G2, con D1–D4 medidos) → 2b (`6bc80be`, parado por G0 mal escrita) → 2c ✓ `4f8a863` (`ok`; paso B: solo Q-ST-80C, 0 peticiones, igual a la servida con tolerancia 0) | **Prueba incremental real:** Q-ST-80C Rev.1 como vigente en una base de trabajo, actualización a Rev.2 por el camino incremental, igualdad con la servida y medida para la decisión abierta | #16 | ~0,01 USD de embeddings |
| 3 ✓ `7f70f61` (`ok`; G1 falló en las 10 cláusulas sin título: la página se muestra solo con título, remate en el 4) | **Enlace a la fuente:** URL de la revisión en cada cita, página cuando se conoce, figuras guardadas bajo la cita y el caso «pie de tabla bajo una figura» | #17 | 0 USD |
| 4 ✓ `cea1cf6` (`ok`; 10 de 27 aprobadas a ciegas, 4 áreas; #97) | **Catálogo:** preguntas de ejemplo sobre los 202, generación, revisión a ciegas del chat y aprobación de Salva | #88 | ~0,10 USD |
| 5 ✓ `808aa29` (`ok`; limpieza pendiente de Salva) | **Cierre:** veredictos, docs y borrado de `data/processed.s18-26/` y de la base de trabajo | — | 0 USD |

Coste total previsto: < 0,25 USD.

## Paradas de Salva

- ✓ **Antes del brief 1** (aprobado el 2026-12-18): descongelar `corpus/`. El manifiesto gana revisión y estado, y
  `corpus/` deja de estar congelado: tiene un camino de actualización (punto 4 del roadmap).
- **Brief 4:** aprobar las entradas del catálogo.
- **Cierre:** borrar `data/processed.s18-26/` y la base de trabajo (irreversible) y mergear la PR.

## Riesgos

- **Q-ST-80C Rev.1 no se puede descargar.** Si es así, otro documento con una revisión anterior en
  Word. Preferencia: uno con juicios en el golden set, para que la medida de la decisión abierta tenga
  contenido.
- **La reconstrucción desde caché no es bit a bit idéntica** (orden, `float32` contra `float64` al
  serializar). La igualdad de vectores se mide con una tolerancia declarada, no a ojo.
- **El sufijo posicional de `chunk_id`.** Una revisión que inserta una cláusula desplaza los sufijos de
  las siguientes. La reconciliación lo absorbe porque compara texto, pero cuenta como «cambiado» lo que
  solo se movió. Se mide en el brief 2. Ahí el hash del texto evita pagar de nuevo el vector.

## Guide

Candidatos, si los números lo sostienen: igualdad entre actualización incremental y reconstrucción
como criterio de aceptación de un pipeline de ingesta; caché de vectores por hash del texto embebido
frente a por identidad del chunk; qué evaluación exige una actualización del corpus (con la medida del
brief 2).

## Hallazgo del brief 4 (para el consolidado)

La revisión a ciegas del catálogo rechaza **15 de 24** respuestas que habían pasado la puerta (estado,
citas literales, `verified`). Aprobadas: 5 de 12 en software y 4 de 12 en los dominios nuevos. Causas:
- atribución equivocada (q04, q37, q44);
- el núcleo de la pregunta declarado como hueco (q26, q31, q35, q42, q44);
- citas mal ensambladas o numeración equivocada (q07, q09, q44);
- mezcla de conceptos (q45, outgassing y offgassing).
Es la medida más directa hasta ahora de #46 (`verified` no prueba el soporte) y de la calidad real
fuera del CORE: las métricas aceptadas (recall 0,84, precisión 0,79) no la ven. Candidato a F2
(página de calidad) y a la Guide.
