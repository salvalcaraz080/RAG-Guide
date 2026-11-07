# UX — Frontend: resumen

> Sesión del proyecto (no pertenece al máster). Objetivo: interfaz moderna y la mejor UX posible para
> RAG-ECSS. Estrategia: **Streamlit al máximo primero; si se queda corto, front-end a medida.**
> Rama `ux-frontend`.

## 1. Qué es buena UX en un RAG con trazabilidad

En un RAG normativo la UX **es** la verificación: el usuario no confía en la respuesta, confía en
poder comprobarla en un clic. De ahí salen los patrones que importan:

- **La cita es un control, no una nota.** Cada `[n]` del texto es interactivo: al pasar el ratón,
  la cláusula (estándar · cláusula · autoridad); al hacer clic, el verbatim al lado de la respuesta,
  sin perder la posición. Mostrar las fuentes en una lista aparte, debajo, obliga a recordar números.
- **Respuesta y fuente lado a lado** en escritorio (el patrón de las herramientas de investigación
  legal y de Perplexity); apiladas en pantallas estrechas.
- **El verbatim se formatea, nunca se reescribe.** Párrafos y tablas legibles en el render; el texto
  citado sigue siendo el del contrato.
- **Señales de confianza visibles y tipadas:** estado de la respuesta (respondida / parcial / fuera
  de alcance), autoridad (normativa frente a informativa), «≈ no literal» en el sitio de la cita,
  «needs review». Siempre desde campos tipados, nunca desde el texto.
- **Progreso honesto.** Sin streaming y con 10–45 s de latencia, la espera se hace soportable con
  tiempo transcurrido y una expectativa ("usually 10–20 s"). **No se inventan fases** que el
  servidor no comunica: una barra de fases falsa es mentirle al usuario, y en este producto la
  honestidad de la UI es parte del producto. Fases reales exigirían que el backend las emita (un job
  con sondeo o eventos de progreso): queda **abierto**.
- **Estado vacío que enseña:** qué cubre el corpus y 3–4 preguntas de ejemplo que se lanzan con un
  clic. Reduce la página en blanco y fija el registro (inglés, preguntas de ingeniero).
- **Discreción con lo técnico:** degradaciones plegadas y resumidas; el diagnóstico solo en dev.
- **Copiar con referencias:** el ingeniero pega la respuesta en un informe; copiar debe llevarse
  la lista de cláusulas citadas.

## 2. Decisión de tecnología

| Opción | Pros | Contras |
|---|---|---|
| Streamlit nativo | cero código de front, tema claro/oscuro, `st.status`, `st.pills`, `st.badge`, `st.feedback`, `st.dialog` | el texto Markdown no es interactivo: un `[n]` no puede abrir nada; cada clic re-ejecuta el script |
| **Streamlit + Custom Components v2** | sin iframe, bidireccional, hereda el tema por variables CSS; el bloque respuesta+fuentes gestiona sus clics **en el navegador, sin rerun** | el bloque central es HTML/JS propio |
| Front a medida (p. ej. React/Vite sobre la API) | control total | otro stack, otro build, otra imagen; coste alto para una demo sin exposición pública |

**Decidido:** Streamlit nativo para la carcasa (tema, cabecera, estado vacío, progreso, sidebar,
diagnóstico) y **un único componente CCv2** para la respuesta con sus citas y su panel de fuentes.
El principio rector no cambia: Streamlit sigue siendo un cliente HTTP fino; `presentation.py`
(puro, testeado) decide qué se pinta y entrega un *view-model*; el componente solo pinta.

**Puerta de salida (preregistrada).** Se migra a front a medida si, tras el brief 2, falla
cualquiera de estas:

1. Clic en un `[n]` → su cláusula visible al lado en < 300 ms percibidos, sin rerun ni salto de
   scroll.
2. Funciona igual en los turnos anteriores del historial, no solo en el último.
3. Cero CSS contra selectores internos de Streamlit (`data-testid`, clases generadas): solo
   `config.toml` y el CSS propio del componente. Lo que no se logre así cuenta como fallo.
4. Claro y oscuro correctos sin código duplicado.

## 3. Lo que queda fuera

- Fases reales de progreso (necesita backend). Abierto.
- ~~Feedback~~ → entra en el brief 6: su destino es el golden set (candidatas «Perfect»).
- Historial de conversaciones entre sesiones: el historial del servidor vive en memoria.
- Exposición pública, auth: decisión de producto ya tomada (más adelante).

## 4. Briefs

1. **Carcasa nativa:** Streamlit 1.66, tema, cabecera, estado vacío, progreso honesto, estado de
   respuesta, sidebar de producto frente a diagnóstico, «Technical limits» resumido.
2. **Bloque de respuesta CCv2:** citas interactivas, panel de fuentes, verbatim formateado, marcas
   inline, copiar con referencias. Cierra con la puerta de salida.
3. **Lectura:** citas con estilo propio, modales normativos, `partial` accionable, título de
   cláusula, contraste AA medido, sin sidebar en producción, tema y «New conversation» arriba.
4. **Dirección visual:** tres direcciones con imagen original o de dominio público, para en la
   elección de Salva, e implementación de la elegida.
5. **Catálogo = golden set con respuesta aprobada:** pregunta exacta, primer turno, clave de
   validez, apagado en modo evaluación, «Precomputed» visible.
6. **Feedback** Poor / Could be better / Perfect; «Perfect» → candidata al golden set, revisada.

La puerta de salida pasó tras el brief 2 (sin migración). Sigue vigente: si un brief solo se puede
hacer con CSS contra internos de Streamlit, se reabre.
