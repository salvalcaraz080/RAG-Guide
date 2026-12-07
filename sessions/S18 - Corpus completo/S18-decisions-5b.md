# S18 · Decisions 5b — Remate del 5: tachado marcado y G2 por shingles distintos

**G2′ se cumple con la regla (a) decidida por el chat** (ver «Remate»). Commiteado con el 5.

Rama `s18-corpus-completo`, sobre `5db1cf9` con el árbol de trabajo del brief 5. **Coste LLM real: 0 USD.**
Sin red. Medición en `data/diagnostics/s18e/`. Avanza #14.

## Declaración previa (escrita antes de medir `s18e`)

El barrido de los 171 DOCX (el del brief 5) encuentra tachado (`w:strike`/`w:dstrike`, 1.361 palabras)
en **12 documentos**: E-AS-50-21C Rev.2, E-AS-50-23C Rev.1, E-AS-50-24C Rev.1, E-AS-50-25C Rev.1,
E-AS-50-26C, E-HB-32-23A Rev.1, E-ST-10-04C Rev.1, E-ST-50-13C, M-ST-40C Rev.1, Q-ST-70-12C Rev.1,
Q-ST-70-60C Rev.1 y U-AS-10C Rev.2. Marcar el tachado parcial añade a los 53 declarados en el brief 5
**dos documentos**: **E-AS-50-21C Rev.2** y **E-ST-10-04C Rev.1** (el resto ya estaba). Lista
declarada del 5b: **55 documentos**. Cualquier chunk que cambie fuera de ella hace parar.

## 1 · Tachado marcado

`accepted_text` emite todo fragmento tachado (`w:strike`/`w:dstrike`) como `[deleted: <texto>]`, une los
fragmentos contiguos (un tabulador o salto entre dos tachados queda dentro de la marca), deja fuera de
la marca los espacios de los extremos y no marca el subrayado. `w:moveFrom` y `w:delText` siguen
excluyéndose. Sustituye la regla de «párrafo entero tachado se lee como vacío». 9 tests nuevos en
`test_accepted_text_edits.py` (entero, parcial, fragmentos separados y contiguos, subrayado,
marcador `<<deleted>>` propio, tachado desactivado).

**Marcas en los chunks de `s18e`: 111, en 10 documentos.**

| Documento | Marcas |
|---|---|
| E-AS-50-24C Rev.1 | 40 |
| E-AS-50-25C Rev.1 | 20 |
| E-ST-10-04C Rev.1 | 19 |
| U-AS-10C Rev.2 | 11 |
| M-ST-40C Rev.1 (vivo) | 8 |
| E-AS-50-23C Rev.1 | 5 |
| E-AS-50-21C Rev.2 | 4 |
| E-AS-50-26C | 2 |
| E-ST-50-13C | 1 |
| Q-ST-70-60C Rev.1 | 1 |

(Q-ST-70-12C Rev.1 y E-HB-32-23A Rev.1 tienen una palabra tachada que no llega a un chunk.) Con la
marca, las definiciones tachadas de M-ST-40C `L.6` dejan de servirse como vigentes sin dejar de
estar: ese documento pasa de 1 chunk quitado y 7 modificados (brief 5) a 3 modificados.

## 2 · G2′ y el oráculo

`pdf_in_chunks_distinct` (shingles distintos del PDF presentes en los chunks) está en
`oracle.csv`; parámetros sin tocar. `s18c` se recalculó con la columna nueva.

## 3 · Guardas

| Guarda | Resultado |
|---|---|
| **G0** contrato intacto | `corpus/manifest.yaml`, `data/processed/` y la huella `ab3fce8b5cb1a0d4` sin tocar. **`data/raw/`: 202 ficheros, hash combinado `56ff8ec276255598`, recalculado, idéntico.** **Cumplida** |
| **G1** solo cambia lo declarado | **Cumplida.** Cambian chunks en 52 documentos, todos de los 55 declarados (los dos que el filtro marca «fuera», `Q-HB-80-02 Part 1A` y `Part 2A`, están declarados con otra grafía). 0 añadidos, **239 quitados**, 512 modificados; total 56.013 → **55.774 chunks** |
| **G2′** shingles distintos | **FALLA. Se para y no se itera.** El conjunto de shingles distintos del PDF presentes en los chunks baja más de 0,5 puntos en **4 documentos**, todos con marcas de tachado |

### Por qué falla G2′ (por documento)

| Documento | Marcas | Distintos `s18c` → `s18e` | Con los tokens de la marca ignorados |
|---|---|---|---|
| E-AS-50-24C Rev.1 | 40 | 81,1 → **78,2** (−2,9) | 81,2 |
| U-AS-10C Rev.2 | 11 | 86,1 → **84,7** (−1,3) | 86,1 |
| E-AS-50-21C Rev.2 | 4 | 74,6 → **73,9** (−0,8) | 74,6 |
| E-AS-50-26C | 2 | 83,7 → **83,2** (−0,6) | 83,7 |

La causa es la propia marca, no una pérdida: el texto tachado **sigue en el chunk, completo**, pero
la palabra `deleted` y los corchetes se insertan en medio y rompen los shingles de 4 palabras que
cruzan el inicio y el final de cada marca (hasta 3 + 3 por marca; con 40 marcas son los 2,9 puntos de
E-AS-50-24C). El PDF no contiene la palabra `deleted`. La última columna recalcula la medida
ignorando únicamente esos tokens `[deleted: … ]` (solo como evidencia, **no** como resultado de la
guarda): en los 4 documentos queda igual o por encima del valor de `s18c`. Los 6 documentos restantes
con marcas pasan G2′ (E-AS-50-23C sube 73,4 → 73,5; E-AS-50-25C −0,2; M-ST-40C −0,04;
E-ST-10-04C, E-ST-50-13C y Q-ST-70-60C sin bajada de más de 0,5).

### Antes y después, documentos con tachado

| Documento | % PDF en chunks | % chunks en PDF |
|---|---|---|
| E-AS-50-21C Rev.2 | 87,0 → 87,0 | 93,9 → 93,4 |
| E-AS-50-23C Rev.1 | 87,2 → 87,3 | 89,1 → 88,9 |
| E-AS-50-24C Rev.1 | 95,0 → 94,4 | 80,9 → 79,2 |
| E-AS-50-25C Rev.1 | 93,3 → 93,4 | 68,3 → 68,1 |
| E-AS-50-26C | 91,9 → 91,9 | 97,7 → 97,5 |
| E-ST-10-04C Rev.1 | 87,0 → 87,0 | 79,7 → 79,7 |
| M-ST-40C Rev.1 (vivo) | 91,8 → 91,8 | 90,9 → 90,9 |
| U-AS-10C Rev.2 | 98,7 → 98,5 | 85,3 → 84,7 |

### Vivos que cambian

**15 de 26**, igual que en el brief 5: E-ST-70-31C 47 modificados, E-ST-70-41C 3 quitados y 43
modificados, E-ST-10-03C 33 y 28, Q-ST-80C 22, Q-ST-40C 3 y 10, Q-ST-10C 7 y 7, Q-HB-80-04A 4 y 5,
Q-ST-30-02C 5, Q-HB-80-02 Part 1A 2 y 3, M-ST-40C 3 (antes 1 y 7), E-ST-40C 1, E-ST-40-07C 1, M-ST-10C
1 y 1, Q-ST-20C 1, Q-HB-80-02 Part 2A 1.

## Remate · Opción (a) aplicada

El oráculo quita de los chunks, antes de hacer shingles, `[deleted:`, `[Equation (image): …]`,
`[Figure …]` y los `$`/`$$`; el contenido marcado se conserva (`strip_system_marks`, con test). Parámetros
de la §0 de decisions-4 sin tocar. **G2′ rehecha sobre `s18e`: ningún documento baja más de 0,5 puntos**
(E-AS-50-24C 81,1 → 80,7; U-AS-10C 86,1 → 85,8; E-AS-50-21C y E-AS-50-26C sin cambio). Los valores
anteriores a la regla quedan en `data/diagnostics/s18e/oracle.pre_rule.csv`.

## 4 · (Superado) Qué necesitaba del chat

1. **G2′ falla por la marca.** Elegir una: (a) el oráculo ignora los tokens de la marca `[deleted: … ]`
   en los chunks, como ya ignora las etiquetas de lista y los títulos (es una regla de normalización
   y no cambia ningún parámetro de la §0 de decisions-4; con ella los 4 documentos quedan igual o por
   encima); (b) otro formato de marca que no rompa shingles (por ejemplo, la marca al principio del
   párrafo en vez de rodear cada fragmento); (c) aceptar la bajada porque el texto sigue.
2. Nada de esto está commiteado y **no se ejecuta el brief 6**: depende de una decisión del chat. El
   `CHANGELOG.md` de 5 y 5b espera a esa decisión.
