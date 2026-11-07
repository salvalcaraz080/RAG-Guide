# UX — Brief 3: lectura de la respuesta y de las fuentes

> Rama `ux-frontend`. Sin coste de LLM: se itera contra los fixtures. **Una pasada real ≤ 0,10 USD**
> solo para la captura final en vivo. Veredictos de los briefs 1 y 2 en sus `UX-uat-*.md`.

---

## 0. Antes de empezar: cerrar lo que está sin commitear

En la rama hay trabajo hecho **fuera de brief** (CHANGELOG 0.76.0 «Indexed standards» + `GET
/api/v1/standards`, y 0.77.0 «revisión de Salva»), **sin commitear y sin decisions**. El chat lo da
por bueno. Escribir `UX-decisions-extra.md` (qué se hizo, por qué y qué tocó del backend: endpoint,
metadata de la ingesta y re-ingesta) y **un commit** solo con eso. Pasar a `pass` en
`records.jsonl` los registros `UX-1-*` y `UX-2-*` según los veredictos. Después, este brief.

## 1. Decisiones

| # | Decisión | Porqué |
|---|---|---|
| R1 | **Una sola línea de estado** por respuesta: insignias + latencia + «Copy with references» a la derecha. La caja de `st.status` se retira al terminar (o se vacía: lo que sea nativo sin CSS); la latencia aparece una vez | Hoy la latencia sale dos veces y el copiar queda al final, lejos |
| R2 | **Las citas literales se leen como citas:** el tramo entre comillas que el view-model ya identifica como cita verificada lleva un estilo propio (fondo tenue o borde izquierdo, del acento) | Distingue lo verbatim de lo que redacta el modelo, que es la diferencia que importa al ingeniero |
| R3 | **Verbos normativos resaltados** (`shall`, `should`, `may`, `can`, y sus negaciones `shall not`…) en negrita en las citas de la respuesta y en el verbatim del panel, con tooltip de su significado ECSS (requisito / recomendación / permiso / posibilidad). Detección en `presentation.py`, por palabra completa y sin cambiar el texto (el invariante de palabras sigue en verde) | En una norma el modal ES el contenido: una `shall` frente a una `should` cambia la obligación |
| R4 | **`partial` accionable:** junto a la insignia, «N aspects not covered ↓», que lleva al bloque de huecos. El bloque de hueco como *callout* con icono por tipo, **parseando las listas de dentro** (hoy pasa «: - metrics specific…» tal cual) | La insignia dice «parcial» pero no qué falta |
| R5 | **Cabecera de tarjeta con el título de la cláusula:** `[n] ECSS-Q-ST-80C Rev.2 · 6.3.5.28 — <título>`. Si el título no viaja en `retrieved_context`, **se añade al contrato** (`section_title` en el átomo, desde los metadatos del chunk; sin re-chunking). Si exige re-ingesta o tocar `corpus/`, se para y se reporta. Quitar el «: » inicial que sale hoy en algunos títulos | El número solo no le dice nada a quien lee |
| R6 | **Jerarquía de la tarjeta:** línea 1 cabecera (R5); línea 2 una sola fila de metadatos (autoridad · «N requirements» con los IDs en tooltip o plegados · ➕); después el verbatim. La meta por átomo (`normative · requirement · added`) en un tono más bajo y solo si la tarjeta tiene más de un átomo | Hoy todo tiene el mismo peso y el texto llega tarde |
| R7 | **Panel a la altura de la ventana:** el `max-height` del panel lateral se ajusta al alto visible bajo la cabecera (sin cortarse antes del input), con su scroll propio | Se corta antes del borde |
| R8 | **Contraste WCAG AA medido**, sobre todo en claro: texto ≥ 4,5:1 (citas, chips, etiquetas, insignias, meta de tarjeta, captions), componentes e iconos ≥ 3:1. Ajustar `config.toml` y el CSS del componente. Medición con axe-core vía Playwright en claro y oscuro: **0 violaciones de contraste** en todas las escenas | Salva: falta contraste en general, sobre todo en claro |
| R9 | **Fuera la sidebar en producción** (no pintar nada en ella, de modo que Streamlit no la muestre). **«New conversation» arriba a la izquierda**, en la fila de la navegación. El diagnóstico sigue en la sidebar solo en dev | La sidebar ya no aporta nada |
| R10 | **Selector de tema System / Light / Dark arriba**, a la izquierda de «New conversation», fuera del menú ⋮. Solo con una API soportada de Streamlit 1.67 para cambiar el tema en ejecución. **Si no la hay, no se hace con trucos** (localStorage del host, recargas, CSS interno): se reporta, el selector se queda en el menú y el chat decide | La regla de no tocar internos de Streamlit sigue; si cae aquí, cuenta para la puerta de salida |

Fuera: avatares y estética (brief 4), re-generar respuestas, cambiar el prompt, el caso de los ~4 s del primer bloque (deuda).

## 2. Tests

- R3: detección de modales (palabra completa, mayúsculas, negaciones, no dentro de otras palabras),
  invariante de palabras sobre todos los fixtures y los ≥ 200 átomos de la muestra.
- R4: el parseo de listas dentro del hueco no pierde ni añade caracteres no blancos.
- R5: con y sin `section_title`; limpieza del «: ».
- Suite completa en verde.

## 3. UAT

Capturas claro/oscuro, 1440/390: respuesta `answered` y `partial` (línea de estado, citas, modales,
callout de huecos), panel con tarjeta de varios átomos y de un átomo, tabla, tooltip de un modal,
panel a la altura de la ventana, cabecera sin sidebar con «New conversation» y tema; informe de axe-core (contraste) en claro y oscuro. Captura final en vivo (1440 claro). `UX-uat-3.md` con
los casos `UX-3-*`; juzga el chat.

## 4. Cierre

`UX-decisions-3.md`, `UX-uat-3.md`, docs, CHANGELOG, **un commit**.
