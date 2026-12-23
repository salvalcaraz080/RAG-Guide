# S20 · Decisions — Brief 5

## Veredicto del brief 4, transcrito
`S20-4-q2` y `S20-4-q3` pasan a `ok` en `records.jsonl`; `records check --closed S20`: 0 pending. El `q1 partial`
del brief 4 (la portada) no tiene registro: era la portada, sin respuesta guardada que referenciar; el chat lo
dejó dicho en el brief y los remates de abajo lo arreglan.

## Remates de la portada
1. **«What it covers»:** el texto del brief, literal, con el número de documentos dinámico
   (`corpus_summary`); test que comprueba que ya no dice «centred on space software».
2. **Destacados por área:** `offered_examples["featured"]` toma el primer ejemplo válido de cada área, en el orden
   del catálogo, hasta `FEATURED_EXAMPLES`; con menos áreas que el tope, completa con el siguiente de cada área en
   rotación. Resultado con el catálogo actual: software (B vs C), estructuras (factores de seguridad),
   materiales (compatibilidad con hidracina) y entorno (carga de la nave). Con tests de las dos reglas.
3. **Filtro por área:** no se pinta; `show_areas` queda en el código. Anotado en ARCHITECTURE §4.

## Limpieza: NO hecha
El brief no lleva la línea «aprobado por Salva el <fecha>», así que no se ha borrado nada: ni
`data/processed.s18-26/`, `.s20-pre/`, `.s20-A/`, `.s20-pre-old/`, ni `data/catalog/catalog.s20-pre.json`, ni
`data/source_assets/clause_pages.s20-3.json`, ni la base `rag_ecss_upd`, ni la rama `s19-corpus-servido`. Queda para
un commit posterior cuando Salva la apruebe. Por eso §0 de ARCHITECTURE no cambia en este punto.

## Guardas
- **G0:** huella `b764629d9ae89e7d`, clave `9448c8a6b0a3a863`, puerta `OPEN`, `accepted.json` sin tocar, `catalog check`
  con 10 válidas.
- **G1:** la portada muestra 4 destacados de 4 áreas distintas (comprobado en el DOM de producción).
- **G2:** 0 `pending` en S20.
- **G3:** suite verde. Coste: 0 USD.
