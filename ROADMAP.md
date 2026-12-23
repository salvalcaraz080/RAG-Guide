# RAG-ECSS — Roadmap post-máster

**Premisa (Salva, 2026-11-27):** ECSS/ESA es el cliente potencial más grande. Lo que se les presente
tiene que estar bien trabajado; el objetivo es que puedan plantearse adquirir la herramienta o
contratar a Salva para mantenerla. Todo se presenta **a ellos primero**: enseñarle a ESA su propio
texto no es distribuirlo a terceros. **Ninguna URL que sirva cláusulas a terceros** hasta tener el
consentimiento de ESA (ECSS License Agreement: ninguna reproducción sin consentimiento explícito).

Modelo de producto en reserva: si la licencia lo impide, se vende el **motor** (cada cliente descarga
e indexa los estándares en su casa). Lo que se construye abajo sirve para los dos modelos.

Fuentes: `sessions/Auditoria post-master/audit-report.md` y `audit-triage.md`.

**Seguimiento:** el roadmap fija las fases y sus criterios de salida. El trabajo concreto vive en
**GitHub Issues** de RAG-ECSS: un milestone por fase (`F0`…`F4`) y un Project en kanban. La deuda
conocida también vive ahí, con la etiqueta `watch`.

*Cerrado el 2026-11-27.*

---

## F0 — Reorganización (S17)

**Objetivo:** que el repo y las instrucciones describan el sistema real y que aguanten una due
diligence técnica (punto 8).
- Instrucciones de Claude Chat reescritas. **Brief 1 (CC):** GitHub Issues, milestones y Project
  desde el triaje; docs, higiene del repo, `init` en la base de dev y `LLM_FALLBACK_MODEL` en la clave.
- Chat: las 26 UAT `pending`; tag `v1.0-master` en la Guide.
- Salva: facturación de GitHub (CI) y límites en las consolas.

**Salida:** CI remoto en verde; `CLAUDE.md` de unas 200 líneas; cero desvíos conocidos.

## F1 — Corpus completo, validado y versionado (puntos 1, 4 y 6)

**Objetivo:** todos los estándares y handbooks activos indexados, con la calidad demostrada y no
supuesta.

Escala, según el inventario del 4 de agosto: **202 documentos activos** (144 estándares y 58
handbooks), frente a los 26 de hoy. 90 están en `.docx`, 81 en `.doc` y **31 solo en PDF**.
1. **Diagnóstico antes de construir:** pasar los 202 por el pipeline actual en modo diagnóstico, sin
   embeber, y medir qué rompe. El informe dimensiona el resto de la fase.
2. **Los 31 PDF:** decisión con trade-off entre un parser de PDF dedicado (aquí entra la opción de un
   modelo de OCR a Markdown, como OCRia) y otro camino. Es el único sitio donde un OCR hace falta: los
   DOC y DOCX siguen por el pipeline validado.
3. Generalizar el parser a los formatos nuevos, con el oráculo de render y sin regresión en los 26.
   Títulos de Q-ST-80C (E1-07) dentro de esta tarea.
4. **Versiones:** activo frente a superseded, revisión de cada documento y re-indexado incremental
   cuando ECSS publica. `corpus/` deja de estar congelado y pasa a tener un camino de actualización.
5. **Enlace a la fuente oficial** en cada cita: el documento en ecss.nl, con su versión.
6. **Golden set y abstención ampliados** a los dominios nuevos, para que la evaluación aceptada cubra
   el corpus que se sirve. Se re-acepta la calidad.

**Salida:** los 202 en la base; la evaluación aceptada sobre el corpus completo, sin regresión en el
CORE; actualización incremental probada con una revisión real.

**Estado (S20, 2026-12-22): F1 cerrada.** Los seis puntos están cumplidos y los tres criterios de
salida también. Una revisión real (Q-ST-80C Rev.1 → Rev.2) entra por `corpus.update`: solo se toca ese
documento, no hay ninguna petición de embedding y la base queda igual a una reconstrucción. Cada cita
enlaza a la página de su revisión en ecss.nl, con la página del PDF cuando se puede comprobar, y las
figuras salen bajo la cita. Queda abierto que la calidad demostrada se concentra en software: la
revisión a ciegas del catálogo rechazó 17 de 27 respuestas que la puerta aprobaba (#97). Detalle en
`sessions/S20 - Versiones y fuente oficial/S20-consolidado.md`.

---

## F2 — Valor para ECSS como mantenedor (puntos 3 y 5)

**Objetivo:** lo que hace que ECSS quiera la herramienta, no solo sus usuarios.
1. **Informe de salud del sistema ECSS** sobre el grafo de referencias del corpus completo:
   referencias rotas, referencias a versiones superseded, ciclos e incoherencias entre estándares.
   Antes hay que validar el extractor (E1-24): un informe así no puede tener falsos positivos sin medir.
2. **Impacto de un Change Request:** qué cláusulas de otros estándares remiten a la que se cambia.
3. **Grafo visual en la app:** navegación del grafo de referencias. Es una herramienta de venta, porque
   hace visible lo que el retrieval ya usa.
4. **Página de calidad:** cómo se mide, los números vigentes, lo que no sabe hacer y por qué una cita
   literal no prueba el soporte.

**Salida:** informe de salud con precisión medida; grafo navegable en la app; página de calidad
publicada en la app.

## F3 — Preparación de la presentación (puntos 2, 7 y 9)

1. **Acceso por token por invitado**, detrás de una sola dependencia, que es el punto donde se
   conecta un SSO. Tope de coste por invitado; `/docs`, `/prompt` y `/search` cerrados (E3-01 a
   E3-04).
2. **Soberanía:** opción demostrada con un modelo alojado en la UE o self-hosted, a través del seam de
   proveedor; despliegue reproducible en su infraestructura (Docker); dependencias sin avisos (E3-08).
3. **Despliegue mínimo restringido:** una URL solo para ESA, con backup y restore probados y el aviso
   del Art. 50.
4. **Encaje con la ECSS MasterDB (DOORS):** investigar qué ofrece y posicionarnos como complemento,
   no como duplicado.
5. **Envío:** correo a la Secretaría con el enlace, el informe de salud y la pregunta de licencia
   (demo y uso comercial).

## F4 — Después de la respuesta

Según conteste ESA: piloto con ellos, o el modelo de motor (instalación en casa del cliente,
documentos tailored propios). El antiguo F2 (juez de soporte por cita con tráfico real, puerta
ampliada a los módulos que deciden la salida) entra aquí, con tráfico de verdad.

---

## Vía de financiación (en paralelo; decisión de Salva)

**ESA BIC Valencia Region** (aeropuerto de Castellón): convocatoria permanente para empresas de
menos de 5 años registradas en Castellón, Alicante o Valencia, con vínculo al sector espacial. Cuenta
expresamente el caso de llevar tecnología no espacial al mercado espacial, que es el nuestro. Hasta
50–60 k€ sin devolución, mentoría y red de contactos de ESA. Exige **constituir una empresa** y
desarrollar la actividad desde las instalaciones del BIC. La ESA BIC de la Región de Murcia es nueva
(2026) y está cerca de Elche.

**ESA Kick-starts (BASS): no encaja.** Exigen usar al menos un activo espacial (satcom, observación de
la Tierra o navegación por satélite).

## Lo que el roadmap no hace

- No sirve cláusulas a terceros sin consentimiento de ESA.
- No re-chunkea por higiene: E1-05, E1-25 y E1-28 entran en F1 solo si la generalización del parser
  ya obliga a re-embeber, y en ese caso entran todos juntos.
