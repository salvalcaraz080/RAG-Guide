# UX — UAT del brief 3: lectura de la respuesta y de las fuentes

**Cómo se ejecutó.** Capturas con Playwright (`scripts/ux_captures.py --brief 3`) en claro y oscuro,
a 1440 y 390 px, contra el **backend de fixtures** (sin coste). Después, una **pasada final en
vivo** en claro a 1440 px, a través del contenedor del front en producción.

**Contraste.** axe-core, regla `color-contrast` con los shadow roots incluidos, se ejecuta en cada
escena. Los resultados están en `data/groundtruth/uat/screens/ux/brief-3/axe.json` y `live/axe.json`, y las métricas en
`metrics.json`.

**Registros.** Los payloads están en `data/groundtruth/generation/runs/uat_ux_3_20261106.json`.
Hay un registro por caso (`session = "UX"`, `brief = 3`), todos con `verdict = pending`
(`records check`: 49 válidos). **Juzga el chat.**

## Casos

Las capturas de este brief se podaron: el estado vigente lo muestran las del brief 4, en `data/groundtruth/uat/screens/ux/brief-4/` (repo RAG-ECSS, sin commitear).

| Caso | Escenas | Premisa | Qué comprobó CC |
|---|---|---|---|
| `UX-3-status-line` | `answered_*`, `partial_*`, `status_tip_*` | Una línea de estado por respuesta: insignias, lo que faltó, la latencia una sola vez y «Copy» a la derecha. La caja de espera se va | La latencia sale una vez. No queda ninguna caja «Answer ready». La insignia lleva su definición al pasar el ratón. A 390 px, «Copy» baja a la segunda fila |
| `UX-3-quotes` | `partial_*`, `table_*` | La cita literal se lee como cita, comillas incluidas; la paráfrasis no | Las citas `literal: true` van sombreadas, y las que la respuesta recorta («…shall be used:») también. La paráfrasis va sin fondo. Test: una cita servida como no literal no se sombrea |
| `UX-3-modals` | `modal_tip_*`, `modal_panel_tip_*` | `shall`/`should`/`may`/`can` y sus negaciones van en negrita, con su significado al pasar el ratón, en las citas y en el verbatim | Tooltip «shall: requirement — mandatory.». `shall not` es una sola forma. En el texto del modelo fuera de las citas no se marca nada. Tests: palabra completa, mayúsculas, negaciones, «May» del mes, y el texto no cambia en 735 textos |
| `UX-3-gaps` | `gaps_*`, `live/gaps_*` | `partial` dice cuántos aspectos faltan y lleva a ellos; cada hueco es un callout por tipo, con su lista | «3 aspects not covered ↓» hace scroll al primer hueco y lo destaca. Los callouts tienen su lista **también en vivo**, que es donde fallaba. Test: la lista ni pierde ni añade un carácter |
| `UX-3-card` | `card_multi_*`, `card_single_*` | Tarjeta: cabecera; una fila con autoridad, requisitos e ➕; después el verbatim; la línea por pasaje solo con varios | «3 requirements» con los ids al pasar el ratón. Con un solo pasaje no sale la línea por pasaje. **Sin título de cláusula: R5 está parado** |
| `UX-3-table` | `table_*` | Una tabla del verbatim conserva sus palabras, con sus modales marcados | Q-HB-80-04A A.3.3.38: «can» va en negrita en la tabla. Test: `with_modals` muestra las mismas palabras que `plain_text` en todos los átomos y en la muestra de tablas |
| `UX-3-panel-band` | `panel_band_*` | El panel lateral cabe entre la barra de la app y la caja de pregunta, con su scroll | Al final de la conversación ocupa de y=56 a y=848, con la caja de pregunta en y=907 (1000 px de alto). Pegado no queda ni bajo la barra ni bajo la caja |
| `UX-3-contrast` | `axe.json` | axe-core no encuentra violaciones de contraste en ninguna escena, en claro ni en oscuro | **0 violaciones en las 24 escenas medidas**, entre 10 y 93 nodos comprobados por escena. La tabla a 390 px queda **sin medir** (§ abajo) |
| `UX-3-no-sidebar` | `header_*`, `dev_*` | Producción sin sidebar; «New conversation» en la fila de la navegación; el diagnóstico en la sidebar de dev | En las cuatro combinaciones: `sidebar_in_production: false` y `sidebar_in_development: true` |

**Parados, sin caso:** R5 (título de cláusula) y R10 (selector de tema fuera del menú). Razones en
`UX-decisions-3.md` §2.

## Contraste: qué se midió de verdad

**El hallazgo.** La regla `color-contrast` de axe-core **lanza una excepción y se salta sola**
(«Cannot read properties of undefined (reading 'getCellFromPoint')») cuando la página tiene varias
respuestas con su panel de scroll propio. La primera versión del script contaba eso como «0
violaciones». Ahora:

- una escena así se marca `measured: false`;
- cada respuesta se mide en su propia página;
- y solo cuentan las escenas con nodos comprobados.

**Resultado.**

| Escenas | Nodos comprobados | Violaciones |
|---|---|---|
| 1440 px, claro y oscuro | 15 / 93 / 88 / 89 / 75 / 73 / 10 | 0 |
| 390 px, claro y oscuro | 15 / 27 / 29 / 41 / 10 | 0 |

Las escenas de 1440 px son vacío, respuesta, parcial, tooltip, tarjeta, tabla y estándares. A 390 px
son las mismas sin tooltip ni tabla.

**Lo que no se pudo medir.** La tabla a 390 px da el mismo error de axe incluso con una sola
respuesta y la hoja cerrada. Su contenido y su CSS son los de 1440 px, donde sí se midió (73 nodos,
0 violaciones).

**El único fallo real** fue el `st.caption` del tema claro (#747a80 sobre #fafaf8, 4,15:1).
Corregido oscureciendo el texto del tema.

## Pasada en vivo y coste

Tres consultas a través del contenedor (`answered_multi`, `partial_gaps`, `followup_turn1`, con sus
preguntas reales), precedidas por una comprobación sin generación (health, `/standards`, front en
producción).

- **3 llamadas, 0,0069 USD** (presupuesto 0,10).
- Latencia del modelo: 10,5–13,3 s.
- **Contraste en vivo:**
  - medidas y con 0 violaciones: vacío, respuesta, tabla y estándares;
  - sin medir: parcial, tooltip y tarjeta. Se midieron con la primera versión del script, que
    compartía página y por eso axe se saltaba la regla. Esas escenas sí están medidas con los
    fixtures, que tienen el mismo render.

  No se repitió la pasada: sería la segunda de pago.

## Qué mirar al juzgar

1. **Sombreado de las citas:** sobre listas largas de citas literales, el fondo pesa visualmente.
2. **Insignias en el componente** en vez de `st.badge`: misma paleta, pero ya no son el elemento
   nativo.
3. **El tono secundario** (metadatos, latencia) va al 72 % de mezcla: cumple AA, aunque baja menos
   que antes.
4. **A 390 px** la fila de navegación queda bajo «New conversation», en dos filas.
5. **Banda del panel:** son valores en px medidos sobre la página de Streamlit 1.67. Si una versión
   nueva cambia la barra o la caja de pregunta, hay que volver a medirlos.

## Veredicto

**Pasa (chat, 2026-11-06).** Casos `UX-3-*` → `ok`. Paradas aceptadas: **R5** pasa al brief 7
(autorizado por Salva); **R10** se queda en el menú ⋮. Es la primera cosa que Streamlit no puede
hacer sin trucos: se anota en la cuenta de la puerta de salida, pero **no dispara la migración**
(la puerta es sobre la interacción con las citas, que sigue pasando). El hallazgo de axe
(`measured: false` en vez de un falso «0») es un buen arreglo de instrumento.
