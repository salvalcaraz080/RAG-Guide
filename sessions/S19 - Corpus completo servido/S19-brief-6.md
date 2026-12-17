# S19 · Brief 6 — Cierre: veredictos, base servida de 202 y documentación

**Rama:** `s19-corpus-servido`, sobre `8529b80`. Un commit, con push. **Coste: 0 USD.**
**Precondición:** Salva ha ejecutado `accepted.py record` sobre
`generation_20261217-150704_rescored_20261217-164645.json` y ha escrito `accepted_by`. Si no, para.

## Veredicto del brief 5

**Brief 5: `ok`. La evaluación sobre los 202 se acepta** (veredicto del chat, 2026-12-17):
- **CORE sin regresión:** recall 0,87 → 0,87 y precisión 0,85 → 0,81 en las 29 de v3.
- **Integridad:** `verified` 1,00, 0 rechazos con citas y 0 abstenciones `answered`.
- **Abstención:** 0,88, con a24 aceptado como variación del modelo. El fallo conocido está en #86.
- **q36:** ningún valor de derating inventado.

Los veredictos de la UAT están en `S19-uat-5.md`: q1 y q2 `partial`, q5-t3 `ko` (#84), el resto `ok`.

## Tareas

1. **Transcribir** los veredictos de `S19-uat-5.md` a `records.jsonl`.
   `records check --closed S19` sin `pending`.
2. **`accepted.py check`** y **`gate`**: tienen que salir `OPEN` con la clave de la evaluación aceptada.
3. **Base servida:** la pila pasa a `rag_ecss_202` con los artefactos de 202 como valor por defecto.
   - `.env.example`, `docker-compose.yml` y RUNBOOK §12, de forma que un clone nuevo sirve 202.
   - Levanta la pila, pasa `scripts.smoke` y comprueba que `GET /api/v1/standards` da 202 documentos.
   - La base `rag_ecss` (26) y `rag_ecss_202_pre_hyphen` **no se borran**: es una operación
     irreversible que decide Salva.
4. **Catálogo:** `catalog check` dice que sus 13 entradas no son válidas con la clave nueva.
   - Sin entradas válidas, el front no ofrece ejemplos. Comprueba que lo hace sin error y en silencio.
   - **No regeneres el catálogo** (S20).
5. **Documentación:**
   - `ARCHITECTURE.md` §0 con todas las cifras vivas del corpus de 202: documentos, chunks en fichero y
     en base, huella, ventana, golden set v4, abstención v3, evaluación aceptada, puerta, retrieval de
     referencia, latencia y catálogo. §7 al día.
   - `CLAUDE.md`, RUNBOOK y CHANGELOG.
6. **Commit** (`chore: …`, `closes #14` si sigue abierta, `refs #16 #17`) y push.

## Qué NO hacer

- No mergear ni abrir la PR: la abre el chat.
- No borrar bases ni carpetas de copia.
- No tocar el prompt, los defaults ni el catálogo.
