# S18 · Brief 4 — Contabilidad de objetos y oráculo de cobertura contra el PDF

**Rama:** `s18-corpus-completo`, sobre `105246e`. Un commit, con push. **Coste LLM declarado: 0 USD.**
Sin red (los PDF de los 171 se descargan solo si no están; ver Tarea 2). **Issues:** avanza #14 y #78;
no las cierra.

## Veredicto del brief 3 (remate)

`ok`. Se confirma la reparación de los huérfanos `require:level2/3`, que pasan al cuerpo de su
sección: descartar texto sin aviso es justo la clase de fallo que F1 elimina. Las 39 secciones vacías
y las 80 anomalías de numeración vienen del fuente: en `full_pass` pasan a la categoría
`informational` y no cuentan para el resultado «con avisos». Con test.

## Objetivo

Medir qué contenido del fuente no llega al texto citable, por documento y por tipo, con dos medidas
independientes. **Se mide; no se repara** (las reparaciones van en el brief 5).

Hoy `prose_coverage` cuenta párrafos por estilo: un párrafo cuenta como «extraído» aunque haya perdido
la ecuación, la figura o el cuadro de texto que llevaba dentro. El diagnóstico de S18 encontró 972
OMML, 2.575 OLE y 5.432 imágenes en los 171 DOCX, y ninguno llega al chunk.

## Tarea 1 — Contabilidad de objetos (en el parser, sin cambiar la salida)

`ParsedDocument` gana un `object_coverage`: por tipo de objeto, cuántos hay en el fuente y en qué
categoría acaba cada uno (`kept`, `dropped` con motivo, `unclassified`). Tipos mínimos: OMML (`m:oMath`
y `m:oMathPara`), OLE **por ProgID** (`Equation.3`, `Equation.DSMT*`, `Visio.*`, `Excel.*`, otros),
imagen (`a:blip`, `v:imagedata`, con formato de `word/media/`), cuadro de texto (`w:txbxContent`,
contando las tablas que tiene dentro), campo (`w:fldSimple` o `w:instrText`, por tipo) y
`w:sdt`. Cada objeto se asigna a la sección que lo contiene. Hoy casi todo será `dropped`, y eso es lo
que se quiere ver.

**Guarda G1:** los chunks de los 171 son idénticos (hash por chunk) a los de `s18b2`.
`object_coverage` se guarda en `processed/` pero no entra en ningún chunk.

## Tarea 2 — Oráculo de cobertura contra el PDF

Los 202 activos tienen `pdf_url`. Para los 171 con Word se descarga el PDF a
`data/diagnostics/s18c/pdf/`, nunca a `data/raw/`, cuyo contrato es un fuente por documento. Es
append-only, y con red solo contra ecss.nl.

Por documento se compara el texto citable (unión de los chunks) con la capa de texto del PDF,
normalizando espacios, guiones de corte, ligaduras y comillas, y quitando encabezados y pies de página
repetidos, el índice y la portada:

- **Cobertura de caracteres** en las dos direcciones: qué fracción del PDF no está en los chunks y al
  revés. Por shingles de palabras, no por la diferencia de longitud.
- **Huecos localizados:** los tramos del PDF de más de N palabras seguidas que no aparecen en los
  chunks, con su página y la sección más probable. Ejemplos en decisions.
- **Cláusulas:** títulos numerados del PDF frente a las secciones parseadas (faltan / sobran).

Herramienta: `corpus/diagnostics/` (mide, no escribe en `data/` salvo bajo `--out`).

**Calibración, antes de mirar los 171:** se fijan N y el umbral de alarma sobre **5 documentos que se
dan por buenos** (E-ST-40C Rev.1, Q-ST-80C Rev.2, M-ST-40C Rev.1, E-ST-70-41C y uno de `.doc`) y se
escriben en decisions **antes** de la pasada completa. No se ajustan después.

**Parada preregistrada (P1):** si en esos 5 la cobertura de caracteres del PDF queda por debajo del
90 % por razones de normalización (no por pérdidas reales), el oráculo no es fiable. CC para,
describe las causas y no ejecuta la pasada completa.

## Tarea 3 — Cruce de las dos medidas

Por documento: los huecos del oráculo explicados por `object_coverage` (una ecuación o un cuadro de
texto perdidos en esa sección) frente a los **no explicados**. Esos últimos son las pérdidas que nadie
está contando. Se agregan por clase y se dan ejemplos.

## Guardas

- **G0 · Contrato intacto:** `corpus/manifest.yaml`, `data/processed/`, la base y la huella
  `ab3fce8b5cb1a0d4`, sin cambios. Todo bajo `full_pass --out data/diagnostics/s18c`.
- **G1:** la de la Tarea 1.
- **G2 · `data/raw/` intacto:** mismo hash en los 202.

## Entregables

- `S18-decisions-4.md`:
  - la tabla de objetos por tipo (y OLE por ProgID), con documentos afectados y su destino;
  - la calibración del oráculo (N y umbral, fijados antes de la pasada);
  - la cobertura por documento (las 20 peores en la tabla, todas en el CSV);
  - los huecos no explicados por clase, con ejemplos;
  - **cuánto afecta a los 26 vivos**;
  - el orden de reparación que CC propone.
- Sin UAT.
- `CHANGELOG.md`; `corpus/RUNBOOK.md` (oráculo y `object_coverage`).
- Un commit (`feat: …`, `refs #14 #78`), push.

## Qué NO hacer

- No convertir OMML ni extraer figuras: eso es el brief 5.
- No tocar el troceo ni el tope de tokens (S19).
- No parsear los 31 PDF-only (brief 6). Para ellos, en este brief solo cuentan la capa de texto y los
  títulos, ya medidos.
