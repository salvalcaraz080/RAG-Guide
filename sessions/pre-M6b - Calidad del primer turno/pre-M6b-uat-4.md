# pre-M6b — UAT del brief 4: reglas de prompt y catálogo nuevo

## Cómo se ejecutó

**Por API**, contra el stack reiniciado con el catálogo aprobado, con `scripts/pre_m6b_uat_4.py
run`:

- dos respuestas del catálogo nuevo, sin coste: q12 y q26;
- una en vivo de plantilla DRD: q17, que costó **0,0038 USD**.

**Por línea de comandos:**

- `scripts.catalog approve` y `check`: clave `cc22cc5ed0afcc6c`, 13 entradas y 0 inválidas;
- `/examples`: `stale` 0 y 11 ofrecidas válidas.

**En el navegador:** dos capturas de Playwright de la q12 servida desde el catálogo, en el front de
desarrollo del stack, en claro y a 1440 px (`q12_catalog`, `q12_catalog_end`). Están en
`data/groundtruth/uat/screens/pre-m6b/brief-4/`.

**Resultados:** `data/groundtruth/generation/runs/uat_pre_m6b_4_20261121.json`. Hay un registro por
caso con `verdict = pending` (`records check`: 101 válidos). **Juzga el chat.**

## Casos

| Caso | Premisa | Qué comprobó CC |
|---|---|---|
| `M6b-4-catalog-state` | La clave cambia con el prompt; `approve` importa las 13 con la clave nueva, 11 ofrecidas en 8 temas, y `/examples` no cuenta ninguna caducada | Antes de `approve`, `stale` 9. Después, `stale` 0 y estas 11 ofrecidas: q07, q06, q23, q04, q19, q12, q21, q11, q09, q25, q02. «Life cycle & reviews» y «Reuse & COTS» vuelven a tener entrada |
| `M6b-4-q12-g3` | q12 responde con M-ST-80 en vez de remitir a él estando entre las fuentes | `served_from: catalog`. La sección «Link to the project risk management» cita la cláusula de remisión [1] y las de M-ST-80 inyectadas ([23], [22]: «Risk management is performed within the normal project management structure…»). **Conserva** un `delegated` a M-ST-80C, con `injected: true`, para el aspecto «detailed software risk management procedure», además del hueco «prioritisation of software risks». Capturas `q12_catalog` y `q12_catalog_end` |
| `M6b-4-q26-g2` | q26 no declara un hueco que una afirmación ya cubre | `served_from: catalog`. Un solo hueco: «software verification status as reported in the verification control document». Las afirmaciones hablan del estado de verificación en el VCD en general, no del software. El juicio de si el hueco aún roza lo cubierto es del chat |
| `M6b-4-q17-g1-live` | Una respuesta en vivo de plantilla DRD da todos los elementos de la cláusula que cita, o dice cuántos hay | `partial`. Sección «Required content» con los requisitos de E-ST-40C H.2.1 citados literalmente, uno por viñeta, sin decir si son todos. Uno queda colgante: «…pointing to topics in the body of the manual by:». Sus ítems **no están en el chunk inyectado**, así que D3 no puede completarlo; además, hay un hueco sobre lo mismo («how the index entries must point to topics in the manual») |

## Observaciones para el juicio

- **q12** cumple G3 en lo central, pero sigue con un `delegated` inyectado. Es el único
  `delegated_to_indexed.injected` de las 26.
- **q17 en vivo** muestra el límite de D3 cuando el troceado corta la lista. Muestra también que G1
  no basta para que la plantilla se lea completa, como dice la revisión.

## Veredicto

**Pasa (chat, 2026-11-21).** Casos `M6b-4-*` → `ok`.
- **q12:** G3 se cumple en lo central. El `delegated` restante («detailed software risk management
  procedure») apunta a un detalle que el material inyectado no trae completo: se acepta.
- **q26:** el hueco es honesto. El VCD es de sistema, y el estado específico del software no aparece.
- **q17 en vivo:** muestra dos límites anotados como deuda. D3 no puede completar una lista que el
  troceado dejó en otro chunk, y la frase introductoria colgante coincide con un hueco sobre lo
  mismo.
- **Incidencia de proceso (chat):** el `verdicts.json` que llegó era el de la revisión anterior,
  porque el chat reutilizó la misma ruta de salida del puente. CC paró correctamente. Las notas por
  caso están restauradas en `verdicts.review-notes.json`. Regla nueva: **un nombre de salida único
  por revisión**.
