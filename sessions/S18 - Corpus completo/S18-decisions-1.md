# S18 · Decisiones del brief 1 — Diagnóstico del corpus completo, sin embeber

Rama `s18-corpus-completo` desde `origin/main` @ `ee094e1`. **Coste LLM real: 0 USD** (ninguna llamada a
modelos ni a embeddings; red solo contra ecss.nl y PyPI). **Sin UAT:** el brief no cambia el producto
servido; no hay `S18-uat-1.md`. Cierra **#12** («Diagnóstico de los 202 documentos activos con el
pipeline actual (sin embeber)»): el título coincide.

## 1 · Remates de S17 (Tarea 0)

- `CLAUDE.md`: CC commitea y hace push de la rama en cada brief; nunca mergea ni abre la PR de cierre
  (la abre el chat y la mergea Salva con «Create a merge commit»). Además, a petición de Salva en la
  sesión, se retira la parada «tocar `corpus/` fuera de `corpus/groundtruth/`».
- `ARCHITECTURE.md` §0, re-derivado con sus comandos: `accepted.py gate` → `bd42221b07a23663`,
  **OPEN**; `scripts.catalog check` → 13 válidas, 0 no válidas; tests → 2.182 al empezar (lo esperado) y
  **2.210** al cerrar, por los tests de este brief.

## 2 · Inventario renovado (Tarea 1)

- Instantáneas de agosto conservadas antes de re-scrapear: `ecss_inventory_full.2026-08-04.csv` y
  `ecss_inventory_software.2026-08-04.csv` (gitignored, como todo `data/inventory/`).
- **Diff por `ecss_number` sobre los 202 activos: cero altas, cero bajas, cero pasos a superseded y
  cero cambios** de `pub_date`, título, revisión o URL. **Ninguno de los 26 tiene revisión nueva: no hay
  candidato para la prueba incremental de S19** en el corpus actual.
- **Dos fallos del scraper**, corregidos con test (fixture, sin red) y re-scrapeo:
  1. *Multiparte.* La web **sí** publica un PDF por parte, pero cada página de parte lista los de
     **todas** las partes (y un zip) y el scraper tomaba siempre el primero (la Parte 1). Ahora gana el
     PDF cuyo nombre lleva el número del documento. 22 URLs cambiaron (15 de E-HB-31-01 y 7 de
     E-HB-32-20; las Partes 1 ya eran correctas); no queda ningún `pdf_url` duplicado.
  2. *Enlaces relativos.* Cinco documentos (E-ST-20-06C Rev.1, E-ST-20-21C, E-ST-60-20C Rev.2,
     E-HB-20-06A, E-HB-32-26A) enlazaban `/wp-content/...` sin host; el downloader falló con
     `MissingSchema`. El scraper resuelve ahora contra la URL de la página.
- **Solo PDF de verdad: 31 documentos** de 202 (171 con Word): E-ST-60-10C, 16 partes de E-HB-31-01,
  8 de E-HB-32-20, E-HB-32-21A/22A/24A/25A/26A y Q-HB-30-03A. Ninguna parte de los handbooks
  multiparte tiene Word en la web.

## 3 · Descarga append-only (Tarea 2)

- Downloader: sin fuente Word cae al `pdf_url` (`data/raw/<stem>.pdf`, bytes mágicos `%PDF` y tamaño
  mínimo, `verify_pdf_payload`) y `--inventory` para leer el inventario completo (por defecto leía solo
  el subconjunto software, 47 filas). Con test.
- Total: **176 ficheros nuevos, 623,7 MB** (171 en la primera pasada, 590,12 MB; 5 tras corregir las
  URLs relativas, 33,56 MB). `data/raw/` queda con 202 ficheros: 90 `.docx`, 81 `.doc` y 31 `.pdf`.
  Fallos de red: **5 en la primera pasada, todos por la URL relativa; 0 tras corregirla**. Sin
  `--force`.

## 4 · Pasada de diagnóstico (Tarea 3)

Herramienta nueva `corpus.diagnostics.full_pass --out data/diagnostics/s18`: encadena manifiesto
derivado (171 documentos con Word) → `build_parse_ready` → `parse_all --partial` → `verify_parser` →
`report` → `graph` → `chunk_all`, todo bajo `--out`, y mide los PDF con `pypdf` (+`cryptography`, dev).
Flags de ruta añadidos a los siete pasos (defaults sin cambiar) y `parse_all --partial` (sin él, un
fallo impide reemplazar `processed/`, y la pasada no habría escrito nada). Con tests.
La pasada se repitió tres veces por mejoras de **medición** (PDF con AES sin `cryptography`; la clase
«referencias sin destino» contaba las `intra_doc_ref`, que no llevan documento destino por diseño; un
documento vacío se clasificaba como limpio). El `chunks.json` de la primera y de la última pasada es idéntico byte a byte
(determinista).

### Guardas

- **G1 · cumplida.** `corpus/manifest.yaml` (hash), `data/processed/` (hash de los 32 ficheros) y
  `input_fingerprint` `ab3fce8b5cb1a0d4` sin cambios; la base no se abrió.
- **G2 · cumplida, con una diferencia explicada.** Los 26 JSON de documento difieren del vivo en **un
  solo campo, `file_path`** (la ruta desde la que se parseó; el `.docx` de `parse_ready/` tiene el
  mismo sha256). Los **13.876 chunks** de esos 26 son idénticos, sin altas ni bajas, ignorando
  `corpus_version` (cambia con el manifiesto: `2026-08-04.91bc8116` → `2026-11-29.e81c016e`).
- **G3 · cumplida.** Los 26 ficheros previos de `data/raw/` conservan su sha256.
- **G4 · cumplida por construcción, sin la verificación de `request_log`.** Ningún módulo de
  `corpus/` ni `corpus/diagnostics/` importa LiteLLM ni `openai`, y no se ejecutó `embed_all`. No
  abrí la base para contrastar `request_log`, así que la ausencia de movimiento no está medida.

### Agregados

| | |
|---|---|
| Documentos activos | 202: **47 limpios, 123 con avisos, 1 roto, 31 solo PDF** |
| Fuente | 90 `.docx`, 81 `.doc` (todas las conversiones LibreOffice ok), 31 `.pdf` |
| `parse_all` | 171/171 sin excepción: **ninguna clase de excepción** |
| Parseado (171) | 26.705 secciones, 13.544 requisitos con ID (123 documentos sin ninguno), 4.015 tablas, 16.716 notas |
| Chunks | **55.703** (13.876 de los 26 vivos + 41.827 nuevos), 7.562.280 tokens estimados |
| **Coste de embeber el corpus completo** | 7.562.280 tokens × 0,02 USD / 1M = **0,151 USD** (precio de la [ficha del modelo](https://developers.openai.com/api/docs/models/text-embedding-3-small), tarifa estándar) |

Los tokens son `chunking.count_tokens` (caracteres / 4), la misma estimación que ya usa el chunker:
sirve para el orden de magnitud del coste, no para facturar al céntimo.

### Clases de fallo, por documentos afectados

| Clase | Docs | Totales | Ejemplo (documento · cláusula) |
|---|---|---|---|
| `chunk:over_512_tokens` (texto citable) | 95 | 1.255 chunks (796 de tabla, 381 de sección, 58 de nota, 20 de requisito); máximo ~2.175 tokens | E-AS-50-24C Rev.1 · `4::t8` |
| `structure:empty_section` (hoja sin cuerpo ni requisito) | 64 | 295 secciones; máximo 53 en Q-HB-80-02 Part 2A | E-AS-50-21C Rev.2 · `3` |
| `structure:numbering_anomaly` (número duplicado o sin padre) | 18 | 80; máximo 17 en E-HB-20-05A | E-ST-34C · `4.4.6.1.5` (sin padre `4.4.6.1`) |
| `chunk:oversized` (requisito que no cabe en la ventana) | 17 | 20 chunks, hasta 685 tokens | E-ST-10-03C Rev.1 · `5.5.1.2` (`..._0750117`) |
| `verify:INV5` (blanda: requisito empieza en minúscula) | 8 | — | E-ST-10C Rev.1 |
| `verify:REC2` (nº de anexos ≠ crudo) | 5 | — | E-HB-20-01A: «annex count 1 != raw Annex1 0» |
| `verify:REC3` (tablas parseadas ≠ tablas del DOCX) | 2 | — | E-ST-50-05C Rev.2: 20 parseadas, 22 en el DOCX |
| `parse:empty_output` | 1 | — | **E-HB-10-12A**: 0 secciones, 0 chunks, 67 tablas descartadas, verifica «OK» |
| `verify:INV3` (letras de anexo no contiguas) | 1 | — | I-ST-30-10C: `B, C, D` en lugar de `A, B, C` |

Ningún documento tiene secciones sin título. **El único «roto» es E-HB-10-12A**, y es un fallo
silencioso: `parse_all` y `verify_parser` lo dan por bueno. Los conteos de referencias (3.305
extraídas; las de otro documento tienen todas destino y las 1.774 restantes son intra-documento) **no
se juzgan** (E1-24, #26).

### PDF (31 documentos, no parseados)

- **9.123 páginas, ~14,4 M de caracteres de capa de texto; solo 2 páginas sin capa** (ambas en
  E-HB-32-25A, de 541 páginas). **Los 31 llevan títulos de cláusula numerados** en el texto extraído.
  **Ninguno necesita OCR.**
- **Los 31 están «cifrados»** (AES, contraseña de usuario vacía): `pypdf` los abre con `cryptography`
  instalada y falla sin ella. Cualquier ruta de PDF en producción necesita esa dependencia.
- Los bloques grandes son E-HB-32-26A (28 MB), E-HB-32-25A (541 páginas) y las partes de E-HB-31-01 y
  E-HB-32-20 (hasta 545 páginas por parte).

### Tabla por documento

CSV completo en `data/diagnostics/s18/documents.csv` y `pdfs.csv` (gitignored). Columnas: formato de
origen, conversión, `parse_all`, secciones, requisitos con ID, tablas, notas, verificación
(fallos duros/blandos), secciones sin título, vacías, anomalías de numeración, chunks, `oversized`,
>512 tokens, referencias extraídas.

| Documento | Fmt | Conv | Parse | Secc | Req ID | Tablas | Notas | Verif (dura/blanda) | Sin título | Vacías | Numer. | Chunks | Oversized | >512 tok | Refs | Resultado |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ECSS-E-AS-11C | doc | ok | ok | 8 | 0 | 4 | 5 | 0/0 | 0 | 0 | 0 | 18 | 0 | 0 | 0 | clean |
| ECSS-E-AS-50-21C Rev.2 | docx | n/a | ok | 18 | 1 | 5 | 0 | 0/0 | 0 | 1 | 0 | 20 | 0 | 0 | 0 | warnings |
| ECSS-E-AS-50-22C Rev.1 | docx | n/a | ok | 15 | 1 | 5 | 0 | 0/0 | 0 | 1 | 0 | 17 | 0 | 0 | 0 | warnings |
| ECSS-E-AS-50-23C Rev.1 | docx | n/a | ok | 4 | 1 | 5 | 0 | 0/0 | 0 | 1 | 0 | 8 | 0 | 0 | 0 | warnings |
| ECSS-E-AS-50-24C Rev.1 | docx | n/a | ok | 13 | 1 | 5 | 0 | 0/0 | 0 | 1 | 0 | 24 | 0 | 1 | 0 | warnings |
| ECSS-E-AS-50-25C Rev.1 | docx | n/a | ok | 11 | 1 | 5 | 0 | 0/0 | 0 | 1 | 0 | 21 | 0 | 4 | 0 | warnings |
| ECSS-E-AS-50-26C | docx | n/a | ok | 8 | 0 | 5 | 1 | 0/0 | 0 | 1 | 0 | 11 | 0 | 0 | 0 | warnings |
| ECSS-E-ST-10-02C Rev.1 | docx | n/a | ok | 118 | 0 | 8 | 37 | 0/0 | 0 | 1 | 0 | 285 | 0 | 23 | 5 | warnings |
| ECSS-E-ST-10-03C Rev.1 | docx | n/a | ok | 197 | 459 | 19 | 234 | 0/0 | 0 | 0 | 0 | 686 | 1 | 27 | 35 | warnings |
| ECSS-E-ST-10-04C Rev.1 | docx | n/a | ok | 402 | 139 | 200 | 124 | 0/0 | 0 | 6 | 0 | 689 | 0 | 49 | 4 | warnings |
| ECSS-E-ST-10-06C | doc | ok | ok | 74 | 0 | 4 | 88 | 0/0 | 0 | 0 | 0 | 121 | 0 | 0 | 4 | clean |
| ECSS-E-ST-10-09C | doc | ok | ok | 72 | 0 | 6 | 41 | 0/0 | 0 | 0 | 0 | 147 | 0 | 0 | 0 | clean |
| ECSS-E-ST-10-11C | doc | ok | ok | 138 | 0 | 5 | 83 | 0/0 | 0 | 0 | 0 | 269 | 1 | 1 | 9 | warnings |
| ECSS-E-ST-10-12C | docx | n/a | ok | 193 | 0 | 22 | 240 | 0/0 | 0 | 0 | 0 | 357 | 1 | 4 | 49 | warnings |
| ECSS-E-ST-10-24C Rev.1 | docx | n/a | ok | 97 | 119 | 5 | 93 | 0/0 | 0 | 0 | 0 | 206 | 0 | 0 | 17 | clean |
| ECSS-E-ST-10C Rev.1 | docx | n/a | ok | 177 | 0 | 9 | 137 | 0/1 | 0 | 4 | 0 | 509 | 0 | 18 | 55 | warnings |
| ECSS-E-ST-20-01C | docx | n/a | ok | 136 | 220 | 15 | 105 | 0/0 | 0 | 0 | 0 | 328 | 0 | 5 | 43 | warnings |
| ECSS-E-ST-20-06C Rev.1 | docx | n/a | ok | 258 | 163 | 12 | 166 | 0/0 | 0 | 0 | 0 | 396 | 0 | 3 | 7 | warnings |
| ECSS-E-ST-20-07C Rev.2 | docx | n/a | ok | 225 | 277 | 9 | 112 | 0/0 | 0 | 1 | 0 | 433 | 0 | 0 | 20 | warnings |
| ECSS-E-ST-20-08C Rev.2 | docx | n/a | ok | 774 | 1233 | 37 | 260 | 0/0 | 0 | 0 | 0 | 1645 | 0 | 3 | 255 | warnings |
| ECSS-E-ST-20-20C | docx | n/a | ok | 286 | 0 | 12 | 70 | 0/0 | 0 | 0 | 0 | 231 | 0 | 8 | 0 | warnings |
| ECSS-E-ST-20-21C | docx | n/a | ok | 47 | 0 | 10 | 25 | 0/0 | 0 | 0 | 0 | 129 | 0 | 4 | 0 | warnings |
| ECSS-E-ST-20-40C | docx | n/a | ok | 177 | 302 | 10 | 205 | 0/0 | 0 | 0 | 0 | 505 | 0 | 58 | 16 | warnings |
| ECSS-E-ST-20C Rev.2 | docx | n/a | ok | 239 | 429 | 12 | 278 | 0/0 | 0 | 0 | 0 | 837 | 2 | 147 | 25 | warnings |
| ECSS-E-ST-31-02C Rev.1 | docx | n/a | ok | 121 | 0 | 12 | 73 | 1/0 | 0 | 0 | 0 | 266 | 0 | 0 | 54 | warnings |
| ECSS-E-ST-31-04C | docx | n/a | ok | 46 | 0 | 8 | 43 | 0/0 | 0 | 0 | 3 | 70 | 0 | 0 | 0 | warnings |
| ECSS-E-ST-31C | doc | ok | ok | 124 | 0 | 7 | 191 | 0/1 | 0 | 0 | 0 | 377 | 0 | 0 | 17 | warnings |
| ECSS-E-ST-32-01C Rev.2 | docx | n/a | ok | 175 | 331 | 6 | 233 | 0/0 | 0 | 0 | 0 | 462 | 1 | 3 | 135 | warnings |
| ECSS-E-ST-32-02C Rev.2 | docx | n/a | ok | 160 | 434 | 7 | 543 | 0/0 | 0 | 0 | 0 | 587 | 0 | 14 | 204 | warnings |
| ECSS-E-ST-32-03C | doc | ok | ok | 39 | 0 | 5 | 48 | 0/0 | 0 | 0 | 0 | 77 | 0 | 0 | 4 | clean |
| ECSS-E-ST-32-08C Rev.1 | doc | ok | ok | 51 | 0 | 5 | 84 | 0/0 | 0 | 1 | 0 | 112 | 0 | 0 | 17 | warnings |
| ECSS-E-ST-32-10C Rev.2 Corr.1 | docx | n/a | ok | 41 | 28 | 10 | 35 | 0/0 | 0 | 0 | 0 | 76 | 0 | 0 | 2 | clean |
| ECSS-E-ST-32-11C | doc | ok | ok | 186 | 0 | 20 | 311 | 0/0 | 0 | 0 | 0 | 314 | 0 | 2 | 4 | warnings |
| ECSS-E-ST-32C Rev.1 | doc | ok | ok | 338 | 0 | 5 | 158 | 0/0 | 0 | 1 | 0 | 956 | 0 | 0 | 7 | warnings |
| ECSS-E-ST-33-01C Rev.2 | docx | n/a | ok | 234 | 442 | 12 | 188 | 0/0 | 0 | 0 | 0 | 593 | 0 | 0 | 44 | clean |
| ECSS-E-ST-33-11C Rev.1 | docx | n/a | ok | 200 | 0 | 39 | 115 | 0/0 | 0 | 1 | 0 | 563 | 0 | 1 | 34 | warnings |
| ECSS-E-ST-34C | doc | ok | ok | 234 | 0 | 18 | 83 | 0/1 | 0 | 4 | 10 | 318 | 0 | 1 | 0 | warnings |
| ECSS-E-ST-35-01C | doc | ok | ok | 225 | 0 | 4 | 156 | 0/0 | 0 | 0 | 0 | 439 | 0 | 0 | 65 | clean |
| ECSS-E-ST-35-02C | doc | ok | ok | 83 | 0 | 9 | 34 | 0/0 | 0 | 0 | 0 | 190 | 0 | 0 | 29 | clean |
| ECSS-E-ST-35-03C | doc | ok | ok | 130 | 0 | 4 | 121 | 0/0 | 0 | 0 | 0 | 389 | 0 | 0 | 42 | clean |
| ECSS-E-ST-35-06C Rev.2 | docx | n/a | ok | 172 | 374 | 11 | 104 | 0/0 | 0 | 1 | 0 | 475 | 0 | 0 | 43 | warnings |
| ECSS-E-ST-35-10C | doc | ok | ok | 162 | 0 | 7 | 70 | 0/1 | 0 | 1 | 0 | 294 | 1 | 10 | 51 | warnings |
| ECSS-E-ST-35C Rev.1 | doc | ok | ok | 186 | 0 | 6 | 232 | 0/0 | 0 | 1 | 0 | 554 | 1 | 7 | 12 | warnings |
| ECSS-E-ST-40-07C Rev.1 | docx | n/a | ok | 271 | 596 | 24 | 351 | 0/0 | 0 | 0 | 0 | 828 | 1 | 6 | 0 | warnings |
| ECSS-E-ST-40-08C | docx | n/a | ok | 184 | 212 | 4 | 109 | 0/0 | 0 | 0 | 0 | 363 | 0 | 3 | 10 | warnings |
| ECSS-E-ST-40C Rev.1 | docx | n/a | ok | 416 | 782 | 39 | 403 | 0/0 | 0 | 0 | 0 | 1094 | 0 | 38 | 44 | warnings |
| ECSS-E-ST-50-02C | doc | ok | ok | 78 | 0 | 5 | 42 | 1/1 | 0 | 0 | 3 | 147 | 0 | 0 | 19 | warnings |
| ECSS-E-ST-50-05C Rev.2 | doc | ok | ok | 163 | 0 | 20 | 90 | 1/0 | 0 | 0 | 0 | 378 | 0 | 0 | 12 | warnings |
| ECSS-E-ST-50-11C | docx | n/a | ok | 527 | 0 | 54 | 420 | 0/0 | 0 | 0 | 0 | 1644 | 0 | 6 | 38 | warnings |
| ECSS-E-ST-50-12C Rev.1 | docx | n/a | ok | 429 | 0 | 16 | 199 | 0/1 | 0 | 0 | 0 | 818 | 0 | 0 | 35 | warnings |
| ECSS-E-ST-50-13C | doc | ok | ok | 135 | 0 | 40 | 83 | 0/0 | 0 | 0 | 2 | 330 | 0 | 2 | 26 | warnings |
| ECSS-E-ST-50-14C | doc | ok | ok | 187 | 0 | 26 | 65 | 0/0 | 0 | 0 | 0 | 266 | 0 | 0 | 5 | clean |
| ECSS-E-ST-50-15C | docx | n/a | ok | 160 | 0 | 30 | 141 | 0/0 | 0 | 0 | 0 | 416 | 0 | 13 | 20 | warnings |
| ECSS-E-ST-50-16C | docx | n/a | ok | 153 | 230 | 41 | 123 | 0/0 | 0 | 0 | 0 | 412 | 0 | 5 | 0 | warnings |
| ECSS-E-ST-50-51C | doc | ok | ok | 40 | 0 | 5 | 20 | 0/0 | 0 | 0 | 0 | 55 | 0 | 0 | 0 | clean |
| ECSS-E-ST-50-52C | doc | ok | ok | 396 | 0 | 21 | 81 | 0/0 | 0 | 0 | 0 | 593 | 0 | 3 | 118 | warnings |
| ECSS-E-ST-50-53C | doc | ok | ok | 60 | 0 | 5 | 10 | 0/0 | 0 | 0 | 8 | 73 | 0 | 0 | 7 | warnings |
| ECSS-E-ST-50C Rev.2 | docx | n/a | ok | 233 | 233 | 6 | 76 | 0/0 | 0 | 1 | 0 | 364 | 0 | 1 | 2 | warnings |
| ECSS-E-ST-60-10C | pdf | — | — | — | — | — | — | — | — | — | — | — | — | — | — | pdf_only |
| ECSS-E-ST-60-20C Rev.2 | docx | n/a | ok | 170 | 151 | 12 | 224 | 0/0 | 0 | 2 | 0 | 363 | 0 | 0 | 5 | warnings |
| ECSS-E-ST-60-21C | docx | n/a | ok | 160 | 0 | 4 | 131 | 0/0 | 0 | 0 | 0 | 328 | 0 | 0 | 10 | clean |
| ECSS-E-ST-60-30C | doc | ok | ok | 124 | 0 | 5 | 184 | 0/0 | 0 | 1 | 0 | 237 | 0 | 0 | 4 | warnings |
| ECSS-E-ST-70-01C | doc | ok | ok | 77 | 0 | 4 | 123 | 0/0 | 0 | 0 | 0 | 199 | 0 | 0 | 12 | clean |
| ECSS-E-ST-70-11C Rev.1 | docx | n/a | ok | 75 | 399 | 6 | 307 | 0/0 | 0 | 0 | 0 | 516 | 0 | 3 | 2 | warnings |
| ECSS-E-ST-70-31C | doc | ok | ok | 358 | 0 | 264 | 71 | 0/0 | 0 | 6 | 0 | 785 | 0 | 3 | 16 | warnings |
| ECSS-E-ST-70-32C | doc | ok | ok | 116 | 0 | 103 | 17 | 0/0 | 0 | 33 | 0 | 244 | 0 | 12 | 0 | warnings |
| ECSS-E-ST-70-41C | docx | n/a | ok | 1378 | 0 | 389 | 2025 | 0/0 | 0 | 11 | 0 | 4821 | 0 | 10 | 18 | warnings |
| ECSS-E-ST-70C | doc | ok | ok | 219 | 0 | 40 | 191 | 0/0 | 0 | 0 | 0 | 556 | 0 | 1 | 11 | warnings |
| ECSS-E-ST-80C | docx | n/a | ok | 110 | 140 | 6 | 77 | 0/0 | 0 | 0 | 0 | 251 | 0 | 0 | 7 | clean |
| ECSS-I-ST-30-10C | docx | n/a | ok | 113 | 55 | 5 | 22 | 1/0 | 0 | 0 | 0 | 140 | 0 | 0 | 0 | warnings |
| ECSS-M-ST-10-01C | doc | ok | ok | 72 | 0 | 7 | 10 | 0/0 | 0 | 0 | 0 | 99 | 0 | 0 | 1 | clean |
| ECSS-M-ST-10C Rev.1 | doc | ok | ok | 133 | 0 | 6 | 8 | 0/0 | 0 | 0 | 0 | 188 | 0 | 0 | 7 | clean |
| ECSS-M-ST-40C Rev.1 | doc | ok | ok | 199 | 0 | 15 | 65 | 0/0 | 0 | 0 | 0 | 372 | 0 | 6 | 3 | warnings |
| ECSS-M-ST-60C | doc | ok | ok | 229 | 0 | 20 | 15 | 0/0 | 0 | 0 | 0 | 276 | 1 | 5 | 11 | warnings |
| ECSS-M-ST-80C | doc | ok | ok | 79 | 0 | 11 | 69 | 0/0 | 0 | 1 | 0 | 134 | 0 | 1 | 4 | warnings |
| ECSS-P-00C Rev.1 | docx | n/a | ok | 55 | 0 | 3 | 8 | 0/0 | 0 | 0 | 2 | 47 | 0 | 0 | 0 | warnings |
| ECSS-Q-ST-10-04C | doc | ok | ok | 57 | 0 | 8 | 25 | 0/0 | 0 | 0 | 0 | 99 | 0 | 0 | 1 | clean |
| ECSS-Q-ST-10-09C Rev.1 | docx | n/a | ok | 72 | 0 | 9 | 26 | 0/0 | 0 | 0 | 0 | 184 | 0 | 0 | 10 | clean |
| ECSS-Q-ST-10C Rev.1 | docx | n/a | ok | 50 | 0 | 7 | 37 | 0/0 | 0 | 0 | 0 | 120 | 0 | 7 | 5 | warnings |
| ECSS-Q-ST-20-07C | doc | ok | ok | 76 | 0 | 5 | 57 | 0/0 | 0 | 2 | 0 | 230 | 1 | 1 | 13 | warnings |
| ECSS-Q-ST-20-08C | doc | ok | ok | 91 | 0 | 14 | 84 | 0/0 | 0 | 0 | 0 | 211 | 0 | 5 | 30 | warnings |
| ECSS-Q-ST-20-10C | doc | ok | ok | 83 | 0 | 8 | 39 | 0/0 | 0 | 1 | 0 | 183 | 0 | 0 | 26 | warnings |
| ECSS-Q-ST-20-30C | docx | n/a | ok | 214 | 0 | 7 | 40 | 0/0 | 0 | 2 | 0 | 287 | 0 | 7 | 5 | warnings |
| ECSS-Q-ST-20C Rev.2 | docx | n/a | ok | 162 | 0 | 13 | 76 | 0/0 | 0 | 5 | 0 | 326 | 0 | 6 | 16 | warnings |
| ECSS-Q-ST-30-02C | doc | ok | ok | 104 | 0 | 20 | 131 | 0/0 | 0 | 0 | 4 | 288 | 0 | 7 | 10 | warnings |
| ECSS-Q-ST-30-09C | doc | ok | ok | 69 | 0 | 5 | 34 | 0/0 | 0 | 0 | 0 | 101 | 0 | 0 | 3 | clean |
| ECSS-Q-ST-30-11C Rev.2 | docx | n/a | ok | 199 | 178 | 44 | 18 | 0/0 | 0 | 3 | 0 | 358 | 0 | 3 | 7 | warnings |
| ECSS-Q-ST-30C Rev.1 | docx | n/a | ok | 167 | 0 | 15 | 96 | 0/0 | 0 | 33 | 0 | 265 | 0 | 11 | 9 | warnings |
| ECSS-Q-ST-40-02C | doc | ok | ok | 66 | 0 | 10 | 26 | 0/0 | 0 | 0 | 0 | 71 | 1 | 1 | 8 | warnings |
| ECSS-Q-ST-40-12C | doc | ok | ok | 11 | 0 | 4 | 6 | 0/0 | 0 | 0 | 0 | 16 | 0 | 0 | 0 | clean |
| ECSS-Q-ST-40C Rev.1 | docx | n/a | ok | 220 | 0 | 10 | 71 | 0/0 | 0 | 0 | 0 | 433 | 0 | 11 | 35 | warnings |
| ECSS-Q-ST-60-03C | docx | n/a | ok | 120 | 230 | 8 | 71 | 0/0 | 0 | 0 | 0 | 339 | 0 | 40 | 56 | warnings |
| ECSS-Q-ST-60-05C Rev.1 | doc | ok | ok | 161 | 0 | 26 | 27 | 1/0 | 0 | 0 | 0 | 307 | 0 | 0 | 21 | warnings |
| ECSS-Q-ST-60-12C | doc | ok | ok | 151 | 0 | 6 | 46 | 0/0 | 0 | 0 | 0 | 292 | 0 | 0 | 19 | clean |
| ECSS-Q-ST-60-13C Rev.2 | docx | n/a | ok | 28 | 0 | 46 | 7 | 0/0 | 0 | 9 | 0 | 112 | 0 | 21 | 0 | warnings |
| ECSS-Q-ST-60-14C Rev.1 | docx | n/a | ok | 84 | 89 | 13 | 30 | 0/0 | 0 | 6 | 0 | 163 | 0 | 0 | 8 | warnings |
| ECSS-Q-ST-60-15C Rev.1 | docx | n/a | ok | 48 | 118 | 11 | 52 | 0/0 | 0 | 0 | 0 | 178 | 0 | 0 | 19 | clean |
| ECSS-Q-ST-60C Rev.4 | docx | n/a | ok | 213 | 531 | 16 | 149 | 0/0 | 0 | 0 | 0 | 686 | 0 | 20 | 100 | warnings |
| ECSS-Q-ST-70-01C Rev.1 | docx | n/a | ok | 191 | 267 | 13 | 183 | 0/0 | 0 | 0 | 0 | 434 | 0 | 2 | 18 | warnings |
| ECSS-Q-ST-70-02C | doc | ok | ok | 116 | 0 | 9 | 69 | 0/0 | 0 | 0 | 0 | 222 | 0 | 0 | 16 | clean |
| ECSS-Q-ST-70-03C | doc | ok | ok | 64 | 0 | 9 | 29 | 0/0 | 0 | 0 | 0 | 105 | 0 | 0 | 1 | clean |
| ECSS-Q-ST-70-04C | doc | ok | ok | 59 | 0 | 4 | 20 | 0/0 | 0 | 0 | 0 | 93 | 0 | 0 | 6 | clean |
| ECSS-Q-ST-70-05C Rev.2 | docx | n/a | ok | 170 | 142 | 18 | 100 | 0/0 | 0 | 1 | 0 | 300 | 0 | 4 | 10 | warnings |
| ECSS-Q-ST-70-06C | doc | ok | ok | 75 | 0 | 4 | 58 | 0/0 | 0 | 0 | 0 | 132 | 0 | 0 | 7 | clean |
| ECSS-Q-ST-70-09C | doc | ok | ok | 76 | 0 | 6 | 30 | 0/0 | 0 | 0 | 0 | 95 | 0 | 0 | 3 | clean |
| ECSS-Q-ST-70-12C Rev.1 | docx | n/a | ok | 294 | 563 | 51 | 461 | 0/0 | 0 | 0 | 0 | 886 | 0 | 4 | 42 | warnings |
| ECSS-Q-ST-70-13C Rev.1 | doc | ok | ok | 48 | 0 | 5 | 17 | 0/0 | 0 | 0 | 0 | 95 | 0 | 0 | 10 | clean |
| ECSS-Q-ST-70-14C | docx | n/a | ok | 77 | 0 | 8 | 48 | 0/0 | 0 | 0 | 0 | 136 | 0 | 0 | 17 | clean |
| ECSS-Q-ST-70-15C | docx | n/a | ok | 257 | 321 | 12 | 166 | 0/0 | 0 | 0 | 0 | 494 | 1 | 3 | 43 | warnings |
| ECSS-Q-ST-70-16C | docx | n/a | ok | 137 | 132 | 12 | 175 | 0/0 | 0 | 0 | 0 | 264 | 0 | 4 | 29 | warnings |
| ECSS-Q-ST-70-17C | docx | n/a | ok | 80 | 0 | 12 | 76 | 0/0 | 0 | 0 | 0 | 155 | 0 | 0 | 3 | clean |
| ECSS-Q-ST-70-18C | doc | ok | ok | 90 | 0 | 6 | 56 | 0/0 | 0 | 0 | 0 | 269 | 0 | 0 | 39 | clean |
| ECSS-Q-ST-70-20C | doc | ok | ok | 32 | 0 | 5 | 10 | 0/0 | 0 | 0 | 0 | 55 | 0 | 0 | 0 | clean |
| ECSS-Q-ST-70-21C | doc | ok | ok | 152 | 0 | 8 | 32 | 0/0 | 0 | 0 | 0 | 242 | 0 | 0 | 7 | clean |
| ECSS-Q-ST-70-22C | doc | ok | ok | 31 | 0 | 4 | 12 | 0/0 | 0 | 0 | 0 | 46 | 0 | 0 | 3 | clean |
| ECSS-Q-ST-70-26C Rev.1 Corr.1 | docx | n/a | ok | 79 | 0 | 15 | 45 | 0/0 | 0 | 0 | 0 | 287 | 0 | 2 | 36 | warnings |
| ECSS-Q-ST-70-28C | doc | ok | ok | 165 | 0 | 5 | 26 | 0/0 | 0 | 0 | 0 | 215 | 0 | 0 | 30 | clean |
| ECSS-Q-ST-70-29C | doc | ok | ok | 60 | 0 | 6 | 28 | 0/0 | 0 | 0 | 0 | 108 | 0 | 0 | 1 | clean |
| ECSS-Q-ST-70-30C | doc | ok | ok | 92 | 0 | 13 | 56 | 0/0 | 0 | 0 | 0 | 247 | 0 | 0 | 43 | clean |
| ECSS-Q-ST-70-31C Rev.1 | docx | n/a | ok | 53 | 107 | 4 | 40 | 0/0 | 0 | 0 | 0 | 136 | 0 | 0 | 12 | clean |
| ECSS-Q-ST-70-36C | doc | ok | ok | 64 | 0 | 18 | 28 | 0/0 | 0 | 0 | 0 | 112 | 0 | 0 | 1 | clean |
| ECSS-Q-ST-70-37C | doc | ok | ok | 41 | 0 | 8 | 23 | 0/0 | 0 | 0 | 0 | 105 | 0 | 2 | 3 | warnings |
| ECSS-Q-ST-70-39C | doc | ok | ok | 148 | 0 | 17 | 69 | 0/1 | 0 | 0 | 2 | 361 | 1 | 6 | 37 | warnings |
| ECSS-Q-ST-70-40C | docx | n/a | ok | 89 | 98 | 7 | 23 | 0/0 | 0 | 0 | 0 | 159 | 0 | 0 | 21 | clean |
| ECSS-Q-ST-70-45C | doc | ok | ok | 98 | 0 | 6 | 23 | 0/0 | 0 | 2 | 0 | 154 | 0 | 0 | 6 | warnings |
| ECSS-Q-ST-70-46C Rev.1 | doc | ok | ok | 82 | 0 | 6 | 34 | 0/0 | 0 | 0 | 0 | 199 | 0 | 1 | 5 | warnings |
| ECSS-Q-ST-70-50C | doc | ok | ok | 164 | 0 | 4 | 51 | 0/0 | 0 | 0 | 0 | 319 | 0 | 0 | 10 | clean |
| ECSS-Q-ST-70-53C | doc | ok | ok | 131 | 0 | 17 | 41 | 0/0 | 0 | 0 | 0 | 170 | 0 | 0 | 5 | clean |
| ECSS-Q-ST-70-54C | docx | n/a | ok | 128 | 0 | 16 | 46 | 1/0 | 0 | 0 | 0 | 166 | 0 | 1 | 8 | warnings |
| ECSS-Q-ST-70-55C | doc | ok | ok | 195 | 0 | 6 | 46 | 0/0 | 0 | 0 | 0 | 194 | 0 | 0 | 7 | clean |
| ECSS-Q-ST-70-56C | doc | ok | ok | 50 | 0 | 4 | 26 | 0/0 | 0 | 0 | 0 | 79 | 0 | 0 | 13 | clean |
| ECSS-Q-ST-70-57C | doc | ok | ok | 54 | 0 | 11 | 37 | 0/0 | 0 | 1 | 0 | 84 | 0 | 0 | 7 | warnings |
| ECSS-Q-ST-70-58C | doc | ok | ok | 176 | 0 | 4 | 61 | 0/0 | 0 | 0 | 0 | 208 | 0 | 0 | 12 | clean |
| ECSS-Q-ST-70-60C Rev.1 | docx | n/a | ok | 297 | 821 | 98 | 532 | 0/0 | 0 | 2 | 0 | 1192 | 0 | 26 | 172 | warnings |
| ECSS-Q-ST-70-61C | docx | n/a | ok | 367 | 1048 | 67 | 410 | 0/0 | 0 | 2 | 0 | 1415 | 1 | 12 | 239 | warnings |
| ECSS-Q-ST-70-71C Rev.1 | docx | n/a | ok | 70 | 245 | 4 | 127 | 0/0 | 0 | 1 | 0 | 299 | 0 | 0 | 56 | warnings |
| ECSS-Q-ST-70-80C | docx | n/a | ok | 220 | 213 | 13 | 97 | 0/0 | 0 | 0 | 1 | 346 | 1 | 4 | 32 | warnings |
| ECSS-Q-ST-70C Rev.2 | docx | n/a | ok | 154 | 257 | 21 | 58 | 0/0 | 0 | 0 | 0 | 352 | 2 | 2 | 47 | warnings |
| ECSS-Q-ST-80C Rev.2 | docx | n/a | ok | 401 | 347 | 18 | 108 | 0/0 | 0 | 6 | 0 | 514 | 0 | 25 | 43 | warnings |
| ECSS-S-ST-00-01C Rev.1 | docx | n/a | ok | 270 | 0 | 5 | 297 | 0/0 | 0 | 4 | 0 | 296 | 0 | 2 | 0 | warnings |
| ECSS-S-ST-00-02C | docx | n/a | ok | 44 | 0 | 7 | 22 | 0/1 | 0 | 0 | 0 | 55 | 0 | 0 | 2 | warnings |
| ECSS-S-ST-00C Rev.2 | docx | n/a | ok | 29 | 0 | 8 | 7 | 0/0 | 0 | 0 | 0 | 47 | 0 | 0 | 1 | clean |
| ECSS-U-AS-10C Rev.2 | docx | n/a | ok | 3 | 1 | 2 | 0 | 0/0 | 0 | 0 | 0 | 13 | 0 | 2 | 0 | warnings |
| ECSS-U-ST-20C | docx | n/a | ok | 154 | 83 | 6 | 54 | 1/0 | 0 | 0 | 0 | 191 | 2 | 2 | 46 | warnings |
| ECSS-E-HB-10-02A | doc | ok | ok | 185 | 0 | 7 | 16 | 0/0 | 0 | 0 | 5 | 198 | 0 | 30 | 0 | warnings |
| ECSS-E-HB-10-03A | docx | n/a | ok | 390 | 0 | 20 | 42 | 0/0 | 0 | 2 | 0 | 472 | 0 | 58 | 0 | warnings |
| ECSS-E-HB-10-12A | doc | ok | ok | 0 | 0 | 67 | 0 | 0/0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | broken |
| ECSS-E-HB-11A | doc | ok | ok | 75 | 0 | 12 | 27 | 0/0 | 0 | 6 | 14 | 85 | 0 | 4 | 0 | warnings |
| ECSS-E-HB-20-01A | docx | n/a | ok | 171 | 0 | 70 | 7 | 1/0 | 0 | 3 | 0 | 269 | 0 | 48 | 0 | warnings |
| ECSS-E-HB-20-02A | doc | ok | ok | 115 | 0 | 5 | 43 | 0/0 | 0 | 2 | 1 | 104 | 0 | 0 | 0 | warnings |
| ECSS-E-HB-20-05A | doc | ok | ok | 350 | 0 | 49 | 21 | 0/0 | 0 | 1 | 17 | 439 | 0 | 32 | 0 | warnings |
| ECSS-E-HB-20-06A | docx | n/a | ok | 75 | 0 | 29 | 3 | 0/0 | 0 | 1 | 0 | 107 | 0 | 5 | 0 | warnings |
| ECSS-E-HB-20-07A | docx | n/a | ok | 248 | 0 | 81 | 23 | 0/0 | 0 | 1 | 0 | 308 | 0 | 25 | 0 | warnings |
| ECSS-E-HB-20-20A | docx | n/a | ok | 110 | 0 | 11 | 2 | 0/0 | 0 | 4 | 0 | 117 | 0 | 10 | 0 | warnings |
| ECSS-E-HB-20-21A | docx | n/a | ok | 47 | 0 | 8 | 20 | 0/0 | 0 | 1 | 0 | 71 | 0 | 12 | 0 | warnings |
| ECSS-E-HB-20-40A | docx | n/a | ok | 191 | 0 | 82 | 10 | 0/0 | 0 | 1 | 0 | 340 | 0 | 43 | 0 | warnings |
| ECSS-E-HB-31-01 Part 10A | pdf | — | — | — | — | — | — | — | — | — | — | — | — | — | — | pdf_only |
| ECSS-E-HB-31-01 Part 11A | pdf | — | — | — | — | — | — | — | — | — | — | — | — | — | — | pdf_only |
| ECSS-E-HB-31-01 Part 12A | pdf | — | — | — | — | — | — | — | — | — | — | — | — | — | — | pdf_only |
| ECSS-E-HB-31-01 Part 13A | pdf | — | — | — | — | — | — | — | — | — | — | — | — | — | — | pdf_only |
| ECSS-E-HB-31-01 Part 14A | pdf | — | — | — | — | — | — | — | — | — | — | — | — | — | — | pdf_only |
| ECSS-E-HB-31-01 Part 15A | pdf | — | — | — | — | — | — | — | — | — | — | — | — | — | — | pdf_only |
| ECSS-E-HB-31-01 Part 16A | pdf | — | — | — | — | — | — | — | — | — | — | — | — | — | — | pdf_only |
| ECSS-E-HB-31-01 Part 1A | pdf | — | — | — | — | — | — | — | — | — | — | — | — | — | — | pdf_only |
| ECSS-E-HB-31-01 Part 2A | pdf | — | — | — | — | — | — | — | — | — | — | — | — | — | — | pdf_only |
| ECSS-E-HB-31-01 Part 3A | pdf | — | — | — | — | — | — | — | — | — | — | — | — | — | — | pdf_only |
| ECSS-E-HB-31-01 Part 4A | pdf | — | — | — | — | — | — | — | — | — | — | — | — | — | — | pdf_only |
| ECSS-E-HB-31-01 Part 5A | pdf | — | — | — | — | — | — | — | — | — | — | — | — | — | — | pdf_only |
| ECSS-E-HB-31-01 Part 6A | pdf | — | — | — | — | — | — | — | — | — | — | — | — | — | — | pdf_only |
| ECSS-E-HB-31-01 Part 7A | pdf | — | — | — | — | — | — | — | — | — | — | — | — | — | — | pdf_only |
| ECSS-E-HB-31-01 Part 8A | pdf | — | — | — | — | — | — | — | — | — | — | — | — | — | — | pdf_only |
| ECSS-E-HB-31-01 Part 9A | pdf | — | — | — | — | — | — | — | — | — | — | — | — | — | — | pdf_only |
| ECSS-E-HB-31-03A | docx | n/a | ok | 100 | 0 | 82 | 43 | 0/0 | 0 | 1 | 0 | 175 | 0 | 2 | 0 | warnings |
| ECSS-E-HB-32-20 Part 1A | pdf | — | — | — | — | — | — | — | — | — | — | — | — | — | — | pdf_only |
| ECSS-E-HB-32-20 Part 2A | pdf | — | — | — | — | — | — | — | — | — | — | — | — | — | — | pdf_only |
| ECSS-E-HB-32-20 Part 3A | pdf | — | — | — | — | — | — | — | — | — | — | — | — | — | — | pdf_only |
| ECSS-E-HB-32-20 Part 4A | pdf | — | — | — | — | — | — | — | — | — | — | — | — | — | — | pdf_only |
| ECSS-E-HB-32-20 Part 5A | pdf | — | — | — | — | — | — | — | — | — | — | — | — | — | — | pdf_only |
| ECSS-E-HB-32-20 Part 6A | pdf | — | — | — | — | — | — | — | — | — | — | — | — | — | — | pdf_only |
| ECSS-E-HB-32-20 Part 7A | pdf | — | — | — | — | — | — | — | — | — | — | — | — | — | — | pdf_only |
| ECSS-E-HB-32-20 Part 8A | pdf | — | — | — | — | — | — | — | — | — | — | — | — | — | — | pdf_only |
| ECSS-E-HB-32-21A | pdf | — | — | — | — | — | — | — | — | — | — | — | — | — | — | pdf_only |
| ECSS-E-HB-32-22A | pdf | — | — | — | — | — | — | — | — | — | — | — | — | — | — | pdf_only |
| ECSS-E-HB-32-23A Rev.1 | docx | n/a | ok | 403 | 0 | 251 | 11 | 0/0 | 0 | 14 | 0 | 575 | 0 | 7 | 0 | warnings |
| ECSS-E-HB-32-24A | pdf | — | — | — | — | — | — | — | — | — | — | — | — | — | — | pdf_only |
| ECSS-E-HB-32-25A | pdf | — | — | — | — | — | — | — | — | — | — | — | — | — | — | pdf_only |
| ECSS-E-HB-32-26A | pdf | — | — | — | — | — | — | — | — | — | — | — | — | — | — | pdf_only |
| ECSS-E-HB-40-01A | docx | n/a | ok | 191 | 0 | 18 | 32 | 0/0 | 0 | 1 | 0 | 228 | 0 | 17 | 0 | warnings |
| ECSS-E-HB-40-02A | docx | n/a | ok | 136 | 0 | 12 | 4 | 0/0 | 0 | 1 | 3 | 169 | 0 | 16 | 0 | warnings |
| ECSS-E-HB-40A | doc | ok | ok | 387 | 0 | 16 | 88 | 0/0 | 0 | 1 | 0 | 497 | 0 | 38 | 0 | warnings |
| ECSS-E-HB-50A | doc | ok | ok | 486 | 0 | 186 | 6 | 0/0 | 0 | 2 | 0 | 564 | 0 | 8 | 0 | warnings |
| ECSS-E-HB-60-10A | doc | ok | ok | 266 | 0 | 35 | 206 | 0/0 | 0 | 1 | 1 | 253 | 0 | 2 | 0 | warnings |
| ECSS-E-HB-60A | doc | ok | ok | 97 | 0 | 9 | 37 | 0/0 | 0 | 1 | 0 | 100 | 0 | 2 | 0 | warnings |
| ECSS-Q-HB-30-01A | doc | ok | ok | 60 | 0 | 5 | 3 | 0/0 | 0 | 1 | 0 | 52 | 0 | 0 | 0 | warnings |
| ECSS-Q-HB-30-03A | pdf | — | — | — | — | — | — | — | — | — | — | — | — | — | — | pdf_only |
| ECSS-Q-HB-30-08A | doc | ok | ok | 49 | 0 | 8 | 1 | 0/0 | 0 | 2 | 0 | 50 | 0 | 3 | 0 | warnings |
| ECSS-Q-HB-70-23A | docx | n/a | ok | 57 | 0 | 10 | 16 | 0/0 | 0 | 2 | 0 | 60 | 0 | 2 | 0 | warnings |
| ECSS-Q-HB-80-01A | doc | ok | ok | 56 | 0 | 11 | 14 | 0/0 | 0 | 0 | 2 | 98 | 0 | 21 | 0 | warnings |
| ECSS-Q-HB-80-02 Part 1A | doc | ok | ok | 231 | 0 | 40 | 26 | 0/0 | 0 | 1 | 1 | 283 | 0 | 20 | 0 | warnings |
| ECSS-Q-HB-80-02 Part 2A | doc | ok | ok | 76 | 0 | 59 | 0 | 0/0 | 0 | 53 | 1 | 201 | 0 | 74 | 0 | warnings |
| ECSS-Q-HB-80-03A Rev.1 | docx | n/a | ok | 65 | 0 | 5 | 4 | 0/0 | 0 | 0 | 0 | 80 | 0 | 7 | 0 | warnings |
| ECSS-Q-HB-80-04A | doc | ok | ok | 122 | 0 | 60 | 20 | 0/0 | 0 | 29 | 0 | 172 | 0 | 14 | 0 | warnings |

## 5 · Lo que CC ve como orden de reparación (sin implementarlo)

1. **E-HB-10-12A** (silencioso, 1 documento): 67 tablas descartadas y ninguna sección. Mirar si es un
   DOCX de solo tablas o un fallo del parser; el verificador debería gritar cuando un documento «ok»
   produce 0 chunks.
2. **Requisitos que no caben (20 chunks, 17 documentos) y texto citable >512 tokens (1.255 chunks, 95
   documentos; el 63 % son tablas).** Decidir antes de embeber el corpus completo: es el mayor volumen
   y toca el chunker y la ventana (#15, tokenizador). No re-chunkear por higiene; sí decidir el tope.
3. **Secciones vacías (295 en 64 documentos) y numeración (80 en 18):** separar lo que es del fuente
   (títulos sin contenido, anexos con saltos) de lo que es del parser. Los máximos (Q-HB-80-02 Part 2A,
   E-HB-20-05A, E-ST-34C) son por donde empezar.
4. **Ocho documentos con fallos duros de verificación** (REC2 ×5, REC3 ×2, INV3 ×1): acotados y
   revisables uno a uno; REC3 (tablas que no llegan al parser) puede perder contenido.
5. **Los 31 PDF-only.** No necesitan OCR: la capa de texto es buena y trae los títulos numerados.
   Decisión de producto del chat: si entran en el corpus y por qué ruta (parser de PDF propio, con
   `cryptography`). Son ~14,4 M de caracteres (≈3,6 M de tokens estimados, el 48 % de los 7,56 M del corpus Word), así
   que condicionan coste y ventana.
6. **Antes de embeber:** 123 documentos no tienen requisitos con ID, así que el retrieval depende de
   secciones y notas para ellos. Embeber cambia la identidad de salida (corpus y embeddings mueven la
   `output_key`): el brief que lo haga declarará su pasada y su coste (estimación: 0,15 USD de
   embeddings sin los PDF).

## 6 · Ajustes de proceso

- `.gitignore` no cubría `data/diagnostics/` (el brief la daba por ignorada): añadida.
- `corpus/diagnostics/` dice «ninguna escribe en `data/`»; `full_pass` escribe solo bajo `--out`.
- `pypdf` y `cryptography` entran como dependencias de desarrollo (`uv add --dev`).
