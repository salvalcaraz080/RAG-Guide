# S18 · Brief 1 — Diagnóstico del corpus completo, sin embeber

**Rama:** `s18-corpus-completo`, desde `main` @ `ee094e1` (merge de la PR #76). Un commit, con push de
la rama. **Coste LLM declarado: 0 USD.** No hay llamadas a modelos ni a embeddings. Red: solo ecss.nl.

**Issues:** cierra **#12** (diagnóstico de los activos con el pipeline actual, sin embeber). Las demás
de F1 no se cierran aquí.

**Autorización de Salva (punto de parada de `CLAUDE.md`):** este brief toca código de `corpus/` fuera
de `corpus/groundtruth/` (scraper, downloader y flags de ruta). **No** toca `corpus/manifest.yaml`,
`data/processed/` ni la base. CC no empieza la Tarea 1 hasta que Salva lo confirme en la sesión.

## Objetivo

Saber qué rompe el pipeline actual cuando recibe todos los documentos activos, con números por
documento y por clase de fallo, para dimensionar el resto de F1. **Se mide; no se repara.**

## Tarea 0 — Remates de S17

1. `CLAUDE.md`, fila «Cierre» y checklist: CC commitea y hace push de la rama de la sesión en cada
   brief; nunca mergea ni abre la PR de cierre; la PR la abre el chat y la mergea Salva con «Create a
   merge commit» (era el brief 4 de S17).
2. `ARCHITECTURE.md` §0 se quedó en el estado anterior al `carry` de S17. Las filas «Evaluación
   aceptada», «Identidad de salida del código» (dice puerta `CLOSED`), «Catálogo de ejemplos» (dice 13
   no válidas) y «Tests» (dice 2.163) se re-derivan **con sus comandos**, no copiando el handoff:
   `accepted.py gate`, `scripts.catalog check`, `pytest --collect-only -q`. Se esperan `OPEN`
   con `bd42221b07a23663`, 13 válidas y 2.182; si sale otra cosa, se anota y se escribe lo medido.
3. `CLAUDE.md`, sección Tests: dice que el CI remoto aún no ha ejecutado un job (#8). Ya corre y
   está en verde: se reescribe con el estado real del último run de `main`, sin cifra viva.

## Tarea 1 — Inventario renovado

1. Copiar `data/inventory/ecss_inventory_full.csv` a `ecss_inventory_full.2026-08-04.csv` **antes**
   de re-scrapear (el scraper sobrescribe y la instantánea de agosto no se puede recuperar).
2. `uv run python -m corpus.scraper`. Red autorizada por este brief.
3. Diff entre los dos inventarios, por `ecss_number` y sobre los activos: altas, bajas, paso a
   superseded, y cambios de `pub_date`, de revisión o de URL. **Cualquier documento de los 26 con
   revisión nueva** se señala aparte: es el candidato para la prueba incremental de S19.
4. **Handbooks multiparte.** En el inventario de agosto, las 16 partes de E-HB-31-01 y las 8 de
   E-HB-32-20 apuntan al PDF de la Parte 1, sin fuente Word. CC mira la página de cada parte y decide
   si el error es del scraper o de la web:
   - si es del scraper: lo arregla con un test (fixture HTML, sin red) y re-scrapea;
   - si la web enlaza de verdad un solo fichero: lo anota, sin inventar URLs.
   En los dos casos el informe dice cuántos documentos quedan **de verdad** solo en PDF.

## Tarea 2 — Descarga append-only

1. Todos los activos que falten en `data/raw/`, **sin `--force`**: nada existente se sobrescribe.
2. Sin fuente Word: el downloader cae al `pdf_url` y guarda el `.pdf` en `data/raw/`, con
   verificación por bytes mágicos (`%PDF`), como `verify_word_payload` hace con Word. El cambio va con
   su test mockeado.
3. Se registra en decisions el total descargado (ficheros y MB) y los fallos de red.

## Tarea 3 — Pasada de diagnóstico, sin embeber

Todo va a `data/diagnostics/s18/` (gitignored): un manifiesto derivado con `corpus.manifest` y
escrito allí, `parse_ready/`, `processed/`, `chunks.json` y los informes. Si `parse_all`,
`chunk_all`, `build_parse_ready` o `graph` no aceptan rutas de entrada o salida, se añaden flags
(`--manifest`, `--out`, cambio mínimo con test). Los defaults no cambian.

Secuencia: `build_parse_ready` → `parse_all` → `verify_parser` → `report` → `graph` → `chunk_all`.
**No** `embed_all`, **no** ingesta, **no** arnés. Un documento que falla no para la pasada: se
captura su excepción y se sigue.

**Por documento** (tabla en decisions, y CSV en `data/diagnostics/s18/`): formato de origen;
conversión LibreOffice ok/ko; `parse_all` ok o clase de excepción; cláusulas, requisitos con ID,
tablas, notas; fallos de `verify_parser`; secciones sin título o vacías y anomalías de numeración;
chunks, `oversized` y los que pasan de 512 tokens con `count_tokens` sobre el texto citable;
referencias extraídas y sin destino resuelto. Los conteos del extractor de referencias **no** se
juzgan (E1-24, #26, no está validado).

**Los PDF no se parsean.** Por fichero: páginas, cifrado sí/no, caracteres de la capa de texto por
página, **páginas sin capa de texto** (candidatas a OCR) y si los títulos de cláusula numerados
(`^\d+(\.\d+)*\s`) aparecen en el texto extraído. Herramienta: la que ya esté en el entorno o una
dependencia de diagnóstico vía `uv add --dev`. Ningún modelo de OCR en este brief.

**Agregados:** documentos por resultado (limpio / con avisos / roto); clases de fallo ordenadas por
documentos afectados, con un ejemplo de cada una (documento y cláusula); totales de chunks y tokens;
**coste estimado de embeber el corpus completo** (tokens × precio vigente de
`text-embedding-3-small`).

## Guardas preregistradas

Si una falla, CC no itera: reporta el porqué de cada caso y para.

- **G1 · Contrato intacto:** `corpus/manifest.yaml`, `data/processed/` y la base, sin cambios.
  `input_fingerprint` de `data/processed/chunks.json` sigue en `ab3fce8b5cb1a0d4`.
- **G2 · Los 26 no se mueven:** cada uno de los 26 sin revisión nueva produce en el diagnóstico el
  mismo `processed/*.json` y los mismos chunks que el vivo (hash por documento). Una diferencia es un
  hallazgo que hay que explicar, no un fallo del diagnóstico, pero se reporta antes de seguir.
- **G3 · `data/raw/` append-only:** los ficheros que ya existían conservan su hash.
- **G4 · Cero coste:** ninguna llamada a LiteLLM ni a embeddings (`request_log` y la consola, sin
  movimiento).

## Entregables

- `S18-decisions-1.md` en la carpeta de la sesión: remates, diff del inventario, multiparte,
  descarga, tabla por documento, sección de PDF, taxonomía de fallos y coste estimado. Termina con
  **lo que CC ve como orden de reparación**, sin implementarlo.
- **Sin UAT:** el brief no cambia el producto servido. Se dice así en decisions y no se crea
  `S18-uat-1.md`.
- `CHANGELOG.md` (scraper, downloader, flags); `corpus/RUNBOOK.md` con los flags y la caída a PDF;
  `ARCHITECTURE.md` §0 solo por la Tarea 0 (las cifras del corpus vivo no cambian).
- Un commit, `closes #12`, push de la rama. Sin PR.

## Qué NO hacer

- No arreglar el parser ni el chunker por lo que salga: eso es el brief 2.
- No editar `corpus/manifest.yaml` ni promover nada del diagnóstico a `data/processed/`.
- No instalar ni probar un modelo de OCR.
- No re-chunkear por higiene (#15).
