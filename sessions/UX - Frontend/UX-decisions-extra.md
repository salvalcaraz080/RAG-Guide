# UX — Decisiones del trabajo fuera de brief (CHANGELOG 0.76.0 y 0.77.0)

> Dos encargos directos de Salva entre los briefs 2 y 3, hechos y probados sin brief. Ya están en
> la rama, en el commit `58adc12` («feat: página de estándares indexados y revisión de UX del
> front»), así que el paso 0 del brief 3 se reduce a este documento y a los veredictos de los
> registros. El chat los da por buenos.

---

## 1. Página «Indexed standards» (0.76.0)

**Encargo:** «una página que liste todos los estándares, para que se pueda consultar si alguno
falta». Se leyó como: el usuario busca el suyo en lo indexado. **No** se compara con el catálogo
ECSS completo (`data/inventory/`, 418 documentos), así que la página no dice qué estándar relevante
falta. Eso queda anotado como pendiente.

**Qué tocó del backend:**

- **Endpoint `GET /api/v1/standards`** (`routers/`, `services/`, `schemas/standards.py`). Devuelve
  un documento por fila con id de cita, id canónico, título, tipo, tier y nº de chunks. Usa
  `LEFT JOIN`, así que un documento sin chunks sale con 0, y va ordenado por id canónico. Solo lee.
- **Metadatos en la ingesta.** `documents.metadata` entraba vacío. Ahora lleva tres campos:
  - `title`, que es el `document_subject` del JSON parseado (p. ej. «Software»);
  - `document_type` y `tier`, que vienen del manifiesto.

  El upsert de documentos actualiza también `metadata`, de modo que una re-ingesta los pone al día.
  Un campo que falte sale `null`: una base cargada antes sigue listando.
- **Re-ingesta** para rellenarlos. Es un upsert idempotente: no borra nada, porque la ingesta no
  borra. Antes se pasó un ensayo en seco (`--dry-run`). Resultado: 26 documentos, 13.695 chunks,
  mismo `input_fingerprint` (`ab3fce8b5cb1a0d4`) y mismas estadísticas léxicas y etiquetas de
  tabla. No se tocó `corpus/`.

**Frontend:**

- Dos páginas con `st.navigation`.
- La página nueva tiene un buscador por id escrito de cualquier forma (`E-ST-40`, `ecss q st 80`) o
  por palabra del título, y la tabla de 26 filas entera, sin scroll interno. Cuando nada coincide,
  lo dice explícitamente: «No indexed standard matches … It is not in the corpus».
- El «26» de la cabecera y del estado vacío sale ahora del endpoint, con caché de 5 min, en lugar
  de la constante `CORPUS_DOCUMENTS`; así se resuelve su TODO. Si el endpoint no responde, la
  cabecera va sin el número y la página explica el error.
- `tests/frontend/fixtures/corpus_standards.json` es una captura real del endpoint, y la sirve
  también el backend de fixtures.

**Tests:** `tests/app/test_standards.py`, los nuevos de la ingesta y
`tests/frontend/test_standards_view.py`.

## 2. Revisión de Salva (0.77.0)

| Petición | Qué se hizo | Nota |
|---|---|---|
| No hay selector de tema | **Era un fallo del brief 1:** `toolbarMode = "minimal"` sin entradas de menú oculta el menú ⋮ entero, y con él el selector. Con `set_page_config(menu_items={"About": …})` el menú tiene System / Light / Dark y «About». La elección persiste en el navegador (comprobado al recargar) | Un selector fuera del menú es R10 de este brief |
| Botones de página pequeños | `st.navigation(position="hidden")` y la navegación como `st.segmented_control` en la cabecera, alineada con el contenido. La cabecera es común a las dos páginas | Los enlaces nativos no se pueden agrandar sin CSS interno |
| Etiquetas sin definición | `help` en las insignias de estado y tooltip en la de autoridad y en la marca ➕. El componente usa un único tooltip de posición fija, porque el panel con scroll recortaría uno hecho con CSS | |
| «+ added» → «by cross-reference» | Dos marcas: «added by cross-reference» (`xref`, `graph_document`, `graph_name`) y «added to complete the clause» (`expansion`). La tarjeta cuenta los pasajes de cada tipo, y una cláusula traída entera lo dice una vez | **Desviación:** la definición pedida («cláusulas citadas por las recuperadas») no vale para la expansión de cláusula. Llamarla «by cross-reference» sería falso |
| Guardar las respuestas de ejemplo | **No hecho:** choca con «sin cache de respuestas». Se anotó como pendiente | Lo recoge el brief 5 |
| «Technical limits» no aporta | Fuera. Solo se queda `routing_filter_empty` («Nothing was found in the standards your question names (…). They may not be indexed.»), con enlace a la lista, porque el lector puede actuar sobre él. El resto sigue en el contrato y en el diagnóstico de dev | |
| Animación de esqueleto en la espera | `components/skeleton/`: HTML y CSS sin script, con la rejilla de la respuesta y sin animación si el sistema pide reducir movimiento | No inventa progreso: solo dice que llega una respuesta |
| Ver la app en producción | El contenedor del front se levantó con `FRONTEND_ENV=production` | Se vuelve a dev con `docker compose up -d frontend` |

## 3. Coste y verificación

- **Sin coste de LLM.** Todo se probó con el backend de fixtures y, la página, en el contenedor.
- **Suite:** 1764 en verde.
- **Capturas:** podadas; el estado vigente, en las del brief 4.
- **Tiempos de la página:** en frío, 3,8 s hasta la tabla.
- **Fallo del script de capturas sin reproducir:** justo tras reconstruir la imagen, el script no
  encontró la tabla dos veces en 30 s. Con un reinicio normal no se reproduce.
