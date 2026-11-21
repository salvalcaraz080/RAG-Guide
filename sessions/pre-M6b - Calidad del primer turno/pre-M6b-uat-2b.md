# pre-M6b — UAT del brief 2b: remates de composición

**Sin coste y sin preguntar a la API.** Las respuestas no se regeneran: `scripts/pre_m6b_uat_2b.py
run` recompone tres guardadas con la composición en marcha y los documentos indexados de la base.

- la **q22** de las candidatas del catálogo;
- un **rechazo**: el fixture `synthetic_out_of_material`, derivado de una captura real;
- la **q09 en vivo** de la UAT del brief 2, que remite a un handbook.

**En el navegador**, con capturas de Playwright (`pre_m6b_uat_2b.py screens`), en claro y a
1440 px. El front de desarrollo apuntaba a `ux_fixture_backend.py --fixtures` sobre esas tres. Las
capturas están en `data/groundtruth/uat/screens/pre-m6b/brief-2b/`.

Los resultados están en `data/groundtruth/generation/runs/uat_pre_m6b_2b_20261115.json`, con el
texto de antes (`before`) y el recompuesto. Hay un registro por caso con `verdict = pending`
(`records check`: 97 válidos). **Juzga el chat.**

## Casos

| Caso | Premisa | Qué comprobó CC |
|---|---|---|
| `M6b-2b-q22-repeated` | Un `delegated` cuya cita ya sirve una afirmación (mismo `[n]`, la mitad de sus palabras de contenido) no se pinta, sigue en `gaps` con `repeated: true`, y la línea de estado cuenta un aspecto | Se mantiene la afirmación «"For procurement documents, ECSS-Q-ST-20 clause 5.4.2 shall apply." [10]». Desaparece el bloque ↪️ que repetía esa misma cita. El hueco está en `gaps` con `repeated: true` y `destination` «ECSS-Q-ST-20C, clause 5.4.2». Queda el bloque ⚠️ con un aspecto. Citas y estado iguales. Captura `q22_repeated_hidden` |
| `M6b-2b-refusal` | El rechazo `out_of_material` dice «I could not find this in the passages retrieved for this question.», seguido de su razón | Texto servido: «I could not find this in the passages retrieved for this question. The reference material covers software and system engineering standards, not mechanism torque margins.». Captura `refusal` |
| `M6b-2b-handbook` | Una remisión a un handbook indexado lleva el encabezado «The standard delegates this to another indexed ECSS document:» | «↪️ The standard delegates this to another indexed ECSS document:», viñeta «… “Reuse of existing software is address in the ECSS-Q-HB-80-01A handbook” [9] → ECSS-Q-HB-80-01A». Captura `q09_handbook` |

## Observación para el juicio

En la captura `refusal`, la insignia de estado dice **«Not in the standards»** justo encima del
texto nuevo. Afirma lo que E1 retira del texto. Queda parada en `pre-M6b-decisions-2b.md` §3.

## Veredicto

**Pasa (chat, 2026-11-15).** Casos `M6b-2b-*` → `ok`. Bien resuelto que «N aspects not covered» no
cuente los huecos ocultos. La insignia «Not in the standards» se corrige en el brief 4 (§0).
