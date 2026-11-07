# UX — Decisiones del brief 1: carcasa nativa de Streamlit

> **Hecho entero, sin CSS.** Streamlit 1.67.0, tema claro/oscuro con IBM Plex autoalojada, cabecera,
> estado vacío con preguntas de ejemplo, espera honesta con tiempo transcurrido, insignias de estado,
> «Technical limits» resumido y sidebar de producto frente a diagnóstico. **Cero selectores internos.**
> Dos cosas reportadas sin crear: la lista de estándares (no hay endpoint) y el `out_of_material`
> real (no salió en siete intentos). Una fuga de dependencias en la imagen del front, encontrada y
> corregida. Pasada real: **0,043 USD** de 0,50.

---

## 1. Hecho, por decisión

| # | Qué se hizo | Nota |
|---|---|---|
| C1 | **Streamlit 1.67.0** (última estable a 2026-11-06; el brief pedía ≥ 1.66). `uv.lock` actualizado | El riesgo nombrado (selectores `section[...]`) no aplica: el front no tenía ni tiene CSS. Verificado por la suite y por las capturas en las dos variantes |
| C2 | `frontend/.streamlit/config.toml`: `[theme]` común (fuente, radios, `baseFontSize = 15`, `paddingTop`) y `[theme.light]` / `[theme.dark]` con sus `sidebar`. Fondo blanco roto `#FAFAF8` / pizarra `#14181D`, un solo acento acero (`#2F5D8A`, en oscuro `#7AA7D6`), sin degradados. **IBM Plex Sans** (400, 400 cursiva, 500, 600, 700) y **IBM Plex Mono** (400–600) en `frontend/static/fonts/` (woff2 latino de Fontsource, licencia OFL al lado), servidas con `server.enableStaticServing` | El `config.toml` va **junto al script** (config de nivel de script de Streamlit), así que aplica igual con `streamlit run` desde `/app` (contenedor) o desde la raíz. Fuente comprobada en el contenedor: `document.fonts.check("16px IBM Plex Sans") == true` |
| C2 | **Ancho de lectura:** `layout="wide"` y todo el contenido en un `st.container(width=1200)` centrado con `horizontal_alignment="center"`; `st.chat_input(width=1200)` | Sin CSS. En 390 px el contenedor encoge sin desbordar (capturas `*_390`) |
| C3 | Cabecera: «RAG-ECSS» + insignia gris «26 standards indexed» + una línea de qué es. Fuera el «Demo interface» | Ver §2.1: el 26 es una constante |
| C4 | Estado vacío: «What it covers» en dos líneas y **4 `st.pills`** con la pregunta **completa** (no una etiqueta corta): enseña el registro, que es para lo que está. Del golden set: q17 (enumerativa), q26 (puntual), q09 (entre estándares), q03 (criticidad). Un clic la lanza (`on_change` → `pending_question`) | Constantes en `presentation.py` |
| C5 | `st.status` con «Searching the standards and writing the answer… N s (usually 10–20 s)»; la petición corre en un hilo y la etiqueta se refresca cada 0,5 s. Al terminar: «Answer ready in X s» (latencia medida en el cliente). **Sin fases.** En los turnos repintados, la latencia va junto a las insignias | Ver §2.3 sobre interrumpir la espera |
| C6 | `st.badge` encima del texto: Answered (verde), **Partial (azul)**, Out of scope y Not in the standards (gris); Needs review (naranja) además del `st.warning` | Partial no es aviso: es una respuesta. Un rechazo no es error: gris |
| C7 | `xref_over_limit` → «N cross-references were not followed (limit reached).»; sin detalle, «Some cross-references…». La lista completa pasa al desplegable «Degradations» del diagnóstico (dev) | Cierra el `partial` de `S14-2-panel-look` |
| C8 | Sidebar de producción: «New conversation» + «About» de tres líneas. Diagnóstico (dev): `st.metric` en dos columnas (latencia servidor y cliente, tokens de entrada y salida, caché leída, coste), una línea con modelo/proveedor/finish/fallback/truncado, presupuesto de entrada, y desplegables: prompt activo, verificación, degradaciones completas, evidencia cruda | Lista de estándares: §2.1 |
| C9 | Errores con `st.error(icon=…)`, sesión perdida con `st.warning(icon=…)`, mismos textos y misma lógica (404 → `session_id=None`). El turno fallido se guarda como `{"error", "session_lost"}` y se repinta igual, no como texto «⚠️ Error:» | |

Todas las decisiones nuevas viven en `presentation.py` (`status_badges`, `degradation_notes`,
`EXAMPLE_QUESTIONS`, `CORPUS_SUMMARY`, `waiting_label`, `done_label`); `streamlit_app.py` solo
pinta. Los emojis de los mensajes de aviso pasaron a iconos Material del propio componente.

## 2. Reportado, no hecho

### 2.1 Lista de estándares (C8) y cifra del corpus (C3)

**El backend no expone qué documentos están indexados** (endpoints: `/query`, `/search`,
`/sessions`, `/prompt`, `/health`). Según el brief, **no se crea**: la sidebar se queda sin lista.
La cabecera sí pedía un indicador, así que la cifra es una constante (`CORPUS_DOCUMENTS = 26`, igual
que la base hoy) con `# TODO: pending decision in Claude Chat`: se desfasa si cambia el corpus. Un
`GET /api/v1/corpus` (documentos y su `doc_id_cite`) resolvería las dos. **Decide el chat.**

### 2.2 Fixtures sin réplica real

- **`out_of_material`: no salió en siete preguntas fuera del corpus** (baterías Li-ion, despliegue de
  paneles, balance térmico, E-ST-20-08C, E-ST-33-01C, outgassing, márgenes de par). Todas se
  sirvieron `partial`, con 2–4 citas tangenciales y el resto como hueco. Es un hallazgo de producto,
  no de UI: con los defaults actuales el modelo casi nunca declara «nada en el material». Una más
  (hidracina) la paró la moderación (400, sin coste de generación).
- **`needs_review`**: tampoco salió, ni aparece en ningún artefacto de `runs/`.
- Los dos se **derivan** de payloads reales (`--derive`), marcados `"synthetic": true` con
  `derived_from`: `synthetic_out_of_material` (de `out_of_domain`, estado y texto de rechazo del
  compositor cambiados) y `synthetic_needs_review` (de `answered_multi`, primera cita en texto a
  `modal_edit`, `literal: false`). Sirven para pintar, no como evidencia del backend.

### 2.3 Límites sin CSS

Nada del brief necesitó CSS. Dos cosas menores que no se tocan por esa regla:
- El hueco superior de la sidebar (la zona del logo de Streamlit).
- Interactuar con la página **durante** la espera re-ejecuta el script y la respuesta en curso no se
  pinta (el servidor sí guarda el turno). Pasaba igual con el `st.spinner` anterior; el chat de
  Streamlit no tiene forma nativa de bloquearlo sin `st.chat_input(disabled=…)` con un rerun extra.

## 3. Encontrado y corregido: la imagen del front llevaba el backend

`frontend/Dockerfile` instalaba con `--no-install-project --no-default-groups --group frontend`, y
`--no-install-project` **sigue instalando las dependencias del proyecto**: la imagen tenía
`fastapi`, `litellm` y `openai` (comprobado con `importlib.util.find_spec` en el contenedor). El
principio «la imagen del front no puede importar el backend» no se cumplía. Ahora
`--only-group frontend`; al quitarlas apareció que `config.py` usa `pydantic-settings`, que solo
llegaba por la fuga, y se añade al grupo `frontend`. En el contenedor reconstruido:
`['pydantic_settings', 'requests', 'streamlit']`.

## 4. Pasada real y fixtures

`scripts/ux_capture_fixtures.py`, contra el stack con los defaults. Comprobación sin generación
antes (`--check`: `/health` y `/search`).

| Fixture | Pregunta | Estado | Citas | Degradaciones | Cubre |
|---|---|---|---|---|---|
| `answered_multi` | q23 | answered | 12 | expansion/xref truncated | varias citas |
| `partial_gaps` | q04 | partial | 8 | xref_truncated | huecos `delegated` ×2 + `not_in_material` |
| `out_of_domain` | marinar pollo | out_of_domain | 0 | — | rechazo |
| `partial_offcorpus` | baterías Li-ion | partial | 3 | — | iba a ser `out_of_material` (§2.2) |
| `review_candidate` | q13 | partial | 4 | — | `needs_review` no salió |
| `xref_over_limit` | q22 | partial | 12 | **xref_over_limit** | C7 |
| `table_verbatim` | q01 | partial | 3 | xref_over_limit | tabla del DRL (Annex A) en el verbatim citado |
| `followup_turn1` / `followup` | q10 t1 → t3 | answered / partial | 7 / 10 | — | seguimiento con anáfora («And what does Q-ST-80 actually make mandatory?») |
| `synthetic_*` | — | — | — | — | §2.2 |

En el verbatim hay **dos formas de tabla**: filas con `|` y cabecera (`ECSS Standard \| Clauses \|
DRD section`) y filas linealizadas «Clave: valor. Clave: valor.». Lo usa el brief 2.

**Coste real: 0,0427 USD** (captura 0,0244; candidatos a `out_of_material`/`needs_review` 0,0183).

## 5. Herramientas de la sesión (`scripts/`)

- `ux_capture_fixtures.py`: la pasada y `--derive`.
- `ux_fixture_backend.py`: backend falso que sirve los fixtures (`fixture:<nombre>` o la pregunta
  exacta), con retardo configurable: el render se itera **sin coste**.
- `ux_captures.py`: las escenas con Playwright, efímero (`uv run --with playwright`), sin entrar en
  las dependencias.
- `ux_uat_records.py`: guarda los payloads en `runs/` y escribe los registros `pending`.

## 6. Tests

`tests/frontend/test_presentation.py`: insignia por cada `Status` del contrato (colores válidos de
`st.badge`, rechazo gris, `partial` no es aviso, `needs_review` detrás), C7 con y sin detalle y sin
lista, filtro de routing con y sin detalle, preguntas de ejemplo (4, distintas, inglés, aceptadas
por el backend), etiquetas de espera. Suite completa en verde (§ cierre en el CHANGELOG).
