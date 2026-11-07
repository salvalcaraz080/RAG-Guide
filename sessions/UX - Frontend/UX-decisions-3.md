# UX — Decisiones del brief 3: lectura de la respuesta y de las fuentes

> **Hecho, salvo dos paradas.** R1–R4 y R6–R9 están implementados, probados con fixtures y en vivo.
> **R5** (título de cláusula) se para: exige ingesta y re-ingesta. **R10** (selector de tema fuera
> del menú) se para: Streamlit 1.67 no tiene API para ello. Coste real: **0,0069 USD**.

---

## 0. Paso previo

El trabajo fuera de brief ya estaba commiteado (`58adc12`), así que el paso 0 quedó en dos cosas:
`UX-decisions-extra.md` y la transcripción de los veredictos. Los 17 `UX-1-*` y `UX-2-*` pasan a
`ok`, con juez `chat`. El enum de registros no tiene `pass`: `ok` es su equivalente. Commit
`83a112c`.

## 1. Por decisión

| # | Qué se hizo | Nota |
|---|---|---|
| R1 | **Una línea de estado** dentro del componente: insignias, «N aspects not covered ↓», latencia y, a la derecha, «Copy with references». La caja de `st.status` va en un `st.empty()` que se vacía al llegar la respuesta (también si falla: el error se pinta debajo) | Las insignias dejan de ser `st.badge`: el copiar es del navegador (Streamlit no tiene API de portapapeles) y tenía que estar en la misma fila. Se pintan con la misma paleta (`--st-{color}-*`) y el icono de Material Symbols |
| R2 | `quote_spans` localiza en la respuesta cada cita que la verificación sirve como **literal** y la pinta con un fondo tenue del acento, comillas incluidas | Normaliza como la composición: sin comillas propias ni puntuación final. El primer intento (un borde izquierdo) se repetía en cada línea partida, así que se dejó solo el fondo |
| R3 | `modal_runs`: `shall`, `should`, `may`, `can`, `shall not`, `should not`, `cannot`, `can not`, por palabra completa y sin distinguir mayúsculas, en negrita y con tooltip de su significado ECSS | Solo **dentro de las citas** de la respuesta (lo que redacta el modelo no es la norma) y en todo el verbatim del panel. «May» junto a una cifra es el mes («15 May 2025»). `may not` no es forma ECSS: se marca `may`. El texto no cambia: test sobre 735 textos |
| R4 | «N aspects not covered ↓» junto a la insignia de un `partial`: hace scroll al bloque de huecos y lo destaca | **El fallo del «: - metrics…» era otro:** el turno guardado no llevaba `gaps` ni `not_found`, así que en vivo el bloque de huecos nunca se reconocía. Los tests pasaban porque construían el turno con la respuesta entera. Ahora el turno lo construye `presentation.assistant_turn` y los tests usan esa misma función |
| R5 | **Parado** | §2 |
| R6 | Tarjeta en tres niveles: cabecera; una fila con autoridad, «N requirements» (los ids al pasar el ratón) y ➕; después el verbatim. La línea por pasaje, en tono secundario, solo con más de un pasaje | |
| R7 | Panel lateral pegado entre la barra de la app y la caja de pregunta: `top` 64 px y `max-height: 100vh − 216 px` | **Medido, no estimado.** La primera prueba engañaba porque Streamlit baja al final del chat y el panel iba pegado al final de su rejilla. Al final de una conversación el panel ocupa de y=56 a y=848, con la caja de pregunta en y=907. Fuera de ese extremo el panel está en su sitio de la rejilla y baja con el contenido, como cualquier elemento pegado |
| R8 | axe-core (`color-contrast`, shadow roots incluidos) en cada escena. La única violación era el `st.caption` del tema claro (4,15:1), así que el texto del tema claro pasa de `#1B2430` a `#0B1119`. El texto secundario del componente es `color-mix`, no opacidad | **Hallazgo de la herramienta:** con varias respuestas en página, la regla de axe lanza una excepción y se salta entera, y el script lo contaba como «0 violaciones». Ahora `_contrast` marca `measured: false` en ese caso y cada respuesta se mide en su propia página. La tabla a 390 px sigue sin poder medirse por el mismo fallo; se mide a 1440 px |
| R9 | En producción no se escribe en la sidebar, así que Streamlit no la muestra. «New conversation» va en la fila de la navegación: vacía la conversación y abre «Ask». «About» queda en el menú ⋮ | El diagnóstico sigue en la sidebar de dev |
| R10 | **Parado** | §2 |

## 2. Paradas

### R5 — título de cláusula

- **No viaja en `retrieved_context`, y la base tampoco lo guarda:** `chunks` no tiene título, y
  `metadata` entra vacío.
- **La única pista en la base no sirve.** Es la cabecera sintética de `embed_text`
  (`[Standard: … | Section: A > B > C]`). Comparé su último tramo con `sections[].title` del JSON
  parseado en los 13.695 chunks: 7.727 coinciden, **5.928 no (43 %)** y 40 no tienen ruta. Falla
  en dos casos:
  - títulos con corchetes, como los «TC[5,5]…» de E-ST-70-41C, que cortan el patrón;
  - requisitos de anexos DRD, cuya ruta lleva subtítulos internos («Introduction») en vez del
    título de la cláusula.
- **La fuente fiable es el JSON parseado**, que el contenedor del API no tiene. Llevarlo a la base
  exige cambiar la ingesta (columna o `chunks.metadata`) y re-ingestar: es la condición de parada
  del brief.
- **Lo que haría falta:**
  - un campo `section_title` en `RetrievedEvidence`;
  - en la ingesta, el título de `sections[]` por `(documento, cláusula)`;
  - una re-ingesta, que es un upsert de unos 3 min y no borra nada.

  La UI ya tiene sitio para él en la cabecera.
- **El «: » inicial que señaló el chat no está en ningún título.** Es el `cite_text` del chunk de
  sección (p. ej. «: Sample of V&V progress» en Q-HB-80-04A A.3.3.38). Quitarlo en la UI cambiaría
  el verbatim; el arreglo está en el parser.

### R10 — selector de tema fuera del menú

Streamlit 1.67 no tiene API para cambiar el tema en ejecución:

- `st.context.theme` es de solo lectura;
- `st.set_option` solo acepta opciones de cliente y de log;
- no hay `set_theme`.

Hacerlo exigiría tocar el almacenamiento del host, forzar una recarga o usar CSS interno, que el
brief prohíbe. El selector se queda en el menú ⋮ (System / Light / Dark). **Cuenta para la puerta
de salida:** es un caso que Streamlit no puede hacer sin trucos.

## 3. Otros cambios

- `done_label` desaparece: la caja de espera ya no se cierra con un texto, se retira.
- `ABOUT` pasa a `presentation.py` y lo usa el menú ⋮.
- `scripts/ux_captures.py`:
  - `Shooter.ask` espera a que haya un bloque de respuesta nuevo o un error, porque «Answer ready»
    ya no existe;
  - nuevas escenas `--brief 3` con axe y la banda del panel;
  - en vivo, si el `[n]` esperado no existe, se usa el primer chip.
- `ux_uat_records.py`: casos `UX-3-*`.
