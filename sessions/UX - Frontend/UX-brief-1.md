# UX — Brief 1: carcasa nativa de Streamlit

> Rama nueva `ux-frontend` desde `main`. Solo `frontend/` (más `pyproject.toml`/`uv.lock`, el
> `Dockerfile` del front y docs). **El backend no se toca.** Una pasada real autorizada:
> **≤ 0,50 USD**, para capturar payloads reales (§3). Contexto y criterios en `UX-resumen.md`.

---

## 0. Principios que no cambian

- Streamlit es un cliente HTTP fino; la imagen del front sigue sin `fastapi`/`litellm`.
- **Qué se pinta lo decide `presentation.py`**, puro y con tests; `streamlit_app.py` solo pinta.
  Todo lo nuevo que sea decisión (etiquetas de estado, resumen de degradaciones, preguntas de
  ejemplo) va ahí.
- Decisiones desde campos tipados, nunca desde el texto de la respuesta.
- **Cero CSS contra selectores internos de Streamlit** (`data-testid`, clases generadas). El aspecto
  sale de `.streamlit/config.toml`. Si algo solo se consigue con CSS interno, no se hace y se reporta.

## 1. Decisiones

| # | Decisión | Porqué |
|---|---|---|
| C1 | Subir Streamlit a **1.66** (o la última estable). Revisar notas de versión por roturas (p. ej. selectores `section[...]`) | CCv2 maduro, `theme.paddingTop`, `st.pills`/`st.badge` |
| C2 | **Tema** en `frontend/.streamlit/config.toml`, claro y oscuro (`[theme.light]`/`[theme.dark]`): neutro tipo herramienta de ingeniería (fondos pizarra/blanco roto, un solo color de acento, sin degradados). Tipografía **IBM Plex Sans** para texto y **IBM Plex Mono** para IDs de cláusula y requisito, **autoalojadas** (static serving; sin CDN: redes corporativas del sector). `layout="wide"` con ancho de lectura contenido | Aspecto sobrio y legible; IDs distinguibles |
| C3 | **Cabecera** compacta: nombre del producto, una línea de qué es, y un indicador del corpus (n.º de estándares). Fuera el «Demo interface — not the product's final frontend» | Dejó de ser cierto |
| C4 | **Estado vacío** (sin mensajes): qué cubre el corpus en dos líneas y **4 preguntas de ejemplo** con `st.pills` (o botones) que lanzan la consulta con un clic. Las preguntas salen del golden set, en `presentation.py` como constante: una enumerativa, una puntual, una entre estándares, una de criticidad | Enseña el registro y quita la página en blanco |
| C5 | **Progreso honesto:** `st.status` (o spinner con tiempo) con **tiempo transcurrido** y la expectativa "usually 10–20 s". **Sin fases inventadas.** Al terminar, el estado se cierra mostrando la latencia | Decisión de producto S12: la latencia se ataca con UI, sin mentir |
| C6 | **Estado de la respuesta** como insignia (`st.badge`) encima del texto: *Answered* / *Partial* / *Out of scope* / *Not in the standards*; *Needs review* como insignia de aviso además del `st.warning` actual. Mapeo en `presentation.py` | Señal de confianza de un vistazo |
| C7 | **«Technical limits»:** `xref_over_limit` se resume en una línea con el **número** de referencias no seguidas («3 cross-references were not followed (limit reached)»), sin la lista. La lista completa pasa al diagnóstico (dev). Cierra el `partial` de `S14-2-panel-look` | Feedback de UAT pendiente |
| C8 | **Sidebar en producción:** «New conversation», lista plegable de los estándares indexados (de dónde salga hoy en el backend; si no hay endpoint, **se reporta y no se crea**: se queda sin lista) y un «About» de tres líneas. **Diagnóstico (dev)** reorganizado con `st.metric` (latencias, tokens, coste) y desplegables para prompt, evidencia cruda, verificación y degradaciones completas | Producto limpio; dev más legible |
| C9 | Mensajes de error y de sesión perdida con el mismo tono y componentes (`st.error`/`st.warning` con icono), sin cambiar su lógica | Coherencia |

La traza de evidencia y el texto de la respuesta **no se rediseñan aquí** (brief 2); solo se adaptan
al tema.

## 2. Tests

- `presentation.py`: mapeo de estado → insignia (todos los `Status`), resumen de degradaciones (C7,
  con y sin detalle), preguntas de ejemplo no vacías y en inglés.
- La suite completa sigue verde.

## 3. Pasada real y fixtures

1. Con Docker levantado, lanzar por la API **8 consultas** que cubran: `answered` con varias citas,
   `partial` con huecos tipados, `out_of_domain`, `out_of_material`, una con `needs_review` o cita no
   literal si sale, una con `xref_over_limit`, una con tabla en el verbatim, un seguimiento con
   anáfora. Elegidas del golden set / UAT previos.
2. Guardar los 8 payloads como **fixtures** en `tests/frontend/fixtures/` (JSON). El brief 2 itera
   el render contra ellos sin coste.
3. Reportar coste real.

## 4. UAT (render)

Capturas con Playwright, **claro y oscuro**, 1440 px y 390 px de ancho: estado vacío, espera en
curso, respuesta `answered`, rechazo, «Technical limits» abierto, sidebar de producción y de dev.
Guardar en `RAG-Guide/sessions/UX - Frontend/captures/brief-1/`. El chat juzga el render.

## 5. Cierre

`UX-decisions-1.md` (incluye cualquier cosa que no se pudo hacer sin CSS interno), `UX-uat-1.md`,
`ARCHITECTURE.md` §4 y `CLAUDE.md` actualizados, CHANGELOG, **un commit**.
