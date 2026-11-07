# UX — UAT del brief 2: bloque de respuesta con citas interactivas

Render del componente, **claro y oscuro, 1440 y 390 px**, con Playwright (`scripts/ux_captures.py
--brief 2`) contra el **backend de fixtures** (sin coste), y una **pasada final en vivo** (claro,
1440 px) contra el backend real **a través del contenedor** del front (:8501, imagen reconstruida).
La medición la hace el propio script dentro de la página: hace clic en un chip y espera dos frames
pintados, y comprueba si la tarjeta está seleccionada y visible, el `scrollTop` del contenedor de
scroll de la página antes y después, y los frames WebSocket que la página envía en el segundo
siguiente (un rerun envía uno).

Datos en `data/groundtruth/uat/screens/ux/brief-2/metrics.json` (fixtures) y `data/groundtruth/uat/screens/ux/brief-2/live/metrics.json` (en
vivo). Payloads en `data/groundtruth/generation/runs/uat_ux_2_20261106.json`; un registro por caso
(`session = "UX"`, `brief = 2`), `verdict = pending` (`records check`: 40 válidos). **Juzga el
chat.**

## Puerta de salida (`UX-resumen.md` §2)

| # | Criterio | Veredicto de CC | Evidencia |
|---|---|---|---|
| 1 | Clic en un `[n]` → su cláusula visible al lado en < 300 ms percibidos, sin rerun ni salto de scroll | **Pasa** | 12 clics con fixtures (3 escenas × 4 combinaciones): **3,1–29,1 ms** hasta dos frames pintados, tarjeta `selected` y visible en los 12, `scrollTop` de la página idéntico antes y después, **0 frames WebSocket** enviados. En vivo: 10,0–11,4 ms, igual en todo lo demás. En 1440 px la tarjeta se ve en el panel lateral; en 390 px, en la hoja inferior (`mode: sheet`), que es «al lado» en lo que una pantalla estrecha permite |
| 2 | Funciona igual en los turnos anteriores, no solo en el último | **Pasa** | `click_earlier_turn`: clic en el **primer** de dos turnos, en las cuatro combinaciones y en vivo; 7,6–24,5 ms, sin rerun. La selección de cada turno sobrevive a los reruns (se guarda por `key`) |
| 3 | Cero CSS contra selectores internos de Streamlit; solo `config.toml` y el CSS propio del componente | **Pasa** | `grep` de `data-testid`, `unsafe_allow_html`, `st.html` y clases `st-` en `frontend/`: nada. El CSS del componente vive en su shadow root y solo usa `var(--st-*)`. (El script de capturas usa `data-testid` para *abrir* la sidebar en 390 px: es automatización de la prueba, fuera de `frontend/`, no estilo) |
| 4 | Claro y oscuro correctos sin código duplicado | **Pasa** | `answer.css` no tiene ninguna regla por modo (ni `prefers-color-scheme` ni clase de tema): el oscuro sale de `[theme.dark]` en `config.toml` vía `--st-*`. Capturas `*_dark_*` frente a `*_light_*` |

**Con los cuatro en verde, no hay migración a front a medida.** El chat lo confirma o lo corrige.

## Casos

Las capturas de este brief se podaron: el estado vigente lo muestran las del brief 4, en `data/groundtruth/uat/screens/ux/brief-4/` (repo RAG-ECSS, sin commitear).

| Caso | Escena | Premisa | Qué comprobó CC |
|---|---|---|---|
| `UX-2-panel` | `panel_*` | Lado a lado en ancho, apilado en estrecho; tarjetas por `ref` con autoridad, ids de requisito y ➕; «In context, not cited» plegado | 60/40 en 1440 px, panel con scroll propio; 390 px apilado |
| `UX-2-hover` | `hover_*_1440` | Hover → estándar · cláusula · autoridad | «ECSS-E-ST-40C Rev.1 · 5.8.2.2 · Normative». No hay hover en 390 px |
| `UX-2-click` | `click_*` | Clic → cláusula al lado < 300 ms, sin rerun ni scroll | §puerta 1 |
| `UX-2-earlier-turn` | `earlier_turn_*` | Un turno anterior funciona igual | §puerta 2 |
| `UX-2-table` | `table_*` | Una tabla aplanada se pinta como tabla sin cambiar una palabra | Q-HB-80-04A §A.3.3.38 (tabla de métrica, 2 columnas); invariante de palabras en test sobre 724 átomos |
| `UX-2-refusal` | `refusal_*` | Un rechazo es su mensaje, sin panel | `refusal_has_panel: false` en las 5 ejecuciones |
| `UX-2-copy` | `copy_*` | Copiar deja en el portapapeles la respuesta en Markdown y su lista `References` | Leído del portapapeles en las 5 ejecuciones (abajo) |
| `UX-2-keyboard` | `keyboard_*` | Chips `button` con `aria-label`, accesibles con teclado, Enter selecciona | Foco en el chip + Enter: `aria-pressed=true`, tarjeta seleccionada; `aria-label` «Source 2: ECSS-Q-ST-80C Rev.2 · 7.1.5 · Normative» |
| `UX-2-not-verbatim` | `not_verbatim_*_1440` | La cita no literal lleva «≈» en su chip | Payload **sintético**; tooltip «Not verbatim» |

### Portapapeles (fixture `followup_turn1`, final)

```
… “The results of metrics collection and analysis shall be included in the software product
assurance reports” [3].

References
[1] ECSS-Q-ST-80C Rev.2, clause 7.1.8
[2] ECSS-Q-ST-80C Rev.2, clause 7.1.5
[3] ECSS-Q-ST-80C Rev.2, clause 7.1.6
[5] ECSS-Q-ST-80C Rev.2, clause 7.1.4
[6] ECSS-Q-HB-80-04A, clause 3.7
[7] ECSS-Q-HB-80-04A, clause A.3.3.38
[8] ECSS-Q-HB-80-04A, clause A.3.1
```

(Falta el `[4]` porque la respuesta no lo cita: los `ref` son los del contexto.)

## Pasada en vivo y coste

Tres consultas del flujo (`followup_turn1` → `partial_gaps` en la misma sesión, y
`out_of_domain`), a través del contenedor. **El primer intento falló por el arnés, no por el
producto** (§ abajo): 2 consultas pagadas. Una de sondeo para diagnosticarlo y el reintento con las
3: **6 llamadas, 0,017 USD** (presupuesto 0,30). Latencia de servidor 13,8–25,9 s en las dos
respuestas y 1,1 s en el rechazo.

## Hallazgo: el primer bloque tras arrancar el proceso tarda ~4 s

En un proceso de Streamlit recién arrancado, el **primer** bloque de respuesta aparece **~3,6–4 s
después** de que llega la respuesta; a partir de ahí es inmediato, también en sesiones nuevas del
mismo proceso. Reproducido en una app mínima con el mismo componente y los mismos datos. Sin el
panel de fuentes no ocurre. No es el escaneo de manifiestos de componentes (0,19 s). Causa sin
aislar. Pasa **una vez por despliegue** y no toca ningún criterio de la puerta. Era lo que hacía
fallar las esperas del arnés tras cada reinicio. **Reportado, sin arreglo.**

## Qué mirar al juzgar

1. **Hoja inferior en 390 px:** tapa la mitad inferior de la pantalla; se cierra con × o Escape.
2. **Panel *sticky*:** al hacer scroll de la página el panel se queda, y su borde superior se corta
   bajo el encabezado de la página.
3. **«≈»:** el glifo es pequeño; en oscuro apenas se distingue del texto.
4. **Tooltip:** puede tapar el texto de la línea de encima.
5. **Tablas desiguales** (formatos de paquete de E-ST-70-41C) se ven en mono, tal cual: ninguna
   captura las enseña; están en el test.

## Veredicto

**Pasa; puerta de salida confirmada en los cuatro criterios: no se migra a front a medida**
(chat, 2026-11-06). Casos `UX-2-*` → `pass`. Lo que se ve en las capturas y se corrige en el brief 3:
el bloque de hueco deja pasar el marcador de lista («: - metrics…»); la cabecera de tarjeta no lleva
el título de la cláusula y uno sale con «: » delante; la tarjeta mezcla demasiados metadatos al mismo
nivel; el panel se corta antes del borde inferior de la ventana; avatares por defecto de Streamlit.
El retardo de ~4 s del primer bloque tras arrancar queda como deuda (una vez por despliegue).
