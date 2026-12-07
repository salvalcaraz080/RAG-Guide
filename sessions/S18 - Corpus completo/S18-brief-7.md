# S18 · Brief 7 — Ruta PDF: los 31 documentos sin Word (#13)

**Rama:** `s18-corpus-completo`, sobre el commit del 6b. Un commit, con push. **Coste LLM: 0 USD.** Sin
red. **Issues:** cierra **#13** si se cumplen las guardas; `refs #14`.

## Objetivo

Que los 31 documentos activos sin fuente Word (E-ST-60-10C y 30 handbooks: 16 partes de E-HB-31-01, 8
de E-HB-32-20, E-HB-32-21A/22A/24A/25A/26A y Q-HB-30-03A) salgan como `ParsedDocument` y sigan el resto
del pipeline (verificación, grafo, troceo) sin ningún camino aparte después del parser. Hechos del
brief 1: 9.123 páginas con capa de texto (salvo 2 en E-HB-32-25A), títulos de cláusula numerados en los
31 y cifrado AES con contraseña vacía.

## Decisiones cerradas

- **Sin OCR ni modelo.** La capa de texto se extrae con `pypdf`. `cryptography` pasa a ser
  dependencia de producción del pipeline (`uv add`), porque los 31 están cifrados.
- **Un adaptador, la misma salida.** `corpus/pdf_parser.py` produce `ParsedDocument`. A partir de ahí,
  `chunk_all`, `graph` y `verify_parser` no saben de dónde vino. `parse_all` elige el adaptador por la
  extensión del fichero en `parse_ready/` (o en `raw/` para los PDF); el manifiesto no cambia de forma.
- **Estructura.** Fuentes, por orden de confianza:
  1. **El outline del PDF** (marcadores), si existe y está numerado: da las cláusulas y su página.
  2. Si no hay outline, **títulos numerados** (`^\d+(\.\d+)*\s+\S` y `Annex [A-Z]`) con un tamaño de
     fuente mayor que el cuerpo, medido con el visitor de `pypdf`.

  Se quitan portada, índice, encabezados y pies con las mismas reglas que ya usa el oráculo (se
  reutilizan, no se copian).
- **Requisitos (solo E-ST-60-10C):** dentro de una cláusula numerada, desde la sección 4 y fuera de
  definiciones, referencias y notas, cada ítem que empieza por `a.`, `b.`… a principio de línea es un
  requisito. Su identidad es la de los documentos sin UID (cláusula y ordinal, como hoy; la letra va
  en #77). Los handbooks no tienen requisitos.
- **Notas:** `NOTE` y `NOTE n` al principio de línea, pegadas a su elemento.
- **Tablas:** sin reconstrucción de celdas. El texto de la tabla entra en su cláusula como bloque de
  texto, con el pie `Table X-Y` delante, y la tabla se registra con `mechanism: pdf_text`. Hay pérdida
  de fidelidad, pero no de contenido. Reconstruir tablas desde un PDF queda fuera de alcance.
- **Figuras y ecuaciones:** un pie `Figure X-Y` deja `[Figure: <pie> (<fig_id>)]` **sin fichero**
  (`figures.json` con `stored: false`, motivo `pdf_vector`). Las ecuaciones quedan como las da la capa
  de texto. El documento se marca `equations: text_layer`, para que la evaluación de S19 lo sepa.
- **Procedencia:** cada sección lleva su página de inicio. Es gratis aquí, y lo necesita #17.
- **Las 2 páginas sin capa de texto** quedan `dropped` con motivo `no_text_layer`.
- Metadato de documento `source_format: pdf`. La cita no cambia de forma.

## Validación (no hay segundo fuente: el oráculo es el propio PDF)

1. **Estructura contra el outline:** cuando el outline se usa como fuente, se compara con los títulos
   numerados del texto, y al revés. Reporta faltantes y sobrantes por documento.
2. **Cobertura:** los shingles distintos de la capa de texto, después de la normalización del oráculo,
   presentes en los chunks. **Mínimo: 95 % por documento.** Al ser el mismo texto, lo que falte es
   pérdida del adaptador.
3. **Muestra manual:** 10 cláusulas (4 de E-ST-60-10C, 3 de una parte de E-HB-31-01 y 3 de E-HB-32-25A),
   comparando título, límites y texto con la página renderizada. Tabla en decisions.
4. **Requisitos de E-ST-60-10C:** recuento manual en 2 cláusulas frente al extraído.

## Guardas preregistradas

- **G0 · Contrato intacto:** `corpus/manifest.yaml`, `data/processed/`, la base, la huella
  `ab3fce8b5cb1a0d4` y `data/raw/`, con el hash de referencia del RUNBOOK. Medición con
  `full_pass --out data/diagnostics/s18g`, que ahora incluye los 202.
- **G1 · Los 171 no se mueven:** chunks idénticos (hash por chunk) a la pasada final del 6b.
- **G2 · Cobertura:** en los 31, la validación 2 da al menos un 95 %. Si un documento queda por debajo,
  se para y se dice por qué.
- **G3 · Muestra:** de las 10 cláusulas de la validación 3, como máximo 1 con un límite o un título mal.
  El recuento de requisitos de la validación 4 se desvía como mucho un 10 %. Si no, se para.
- **G4 · `verify_parser`:** ningún fallo duro en los 31 (INV7 incluido).

## Entregables

- `S18-decisions-7.md`:
  - por documento: fuente de estructura (outline o títulos), cláusulas, páginas, chunks, tokens y
    cobertura;
  - la comparación con el outline;
  - las tablas de G3;
  - los totales del corpus completo de 202: chunks, tokens, coste estimado de embeber y chunks de más
    de 512 tokens, que es la entrada de S19.
- Sin UAT.
- `CHANGELOG.md`; `ARCHITECTURE.md` §5 (el adaptador PDF); `corpus/RUNBOOK.md`. Un commit
  (`feat: adaptador PDF…`, `closes #13`, `refs #14`), push.

## Qué NO hacer

- No reconstruir tablas ni extraer figuras vectoriales de los PDF.
- No añadir OCR ni modelos.
- No promover nada a `data/processed/` ni embeber.
