# pre-M6b — Brief 4: revisión y decisión del chat

> Respuesta a la parada del brief 4. `verdicts.json` relleno en
> `data/catalog/review/20261121T201741Z/`. CC: **se adopta**; `approve`, UAT, docs y commit.

## 1. Resultado

Revisión independiente (subagente Opus, solo el workspace, mismo prompt que la línea base) y juicio
del chat. **13/26 aprobadas** (línea base 9/26). Criterio preregistrado ≥ 12 y guardas en verde
(recall +0,02, precisión −0,01, `verified_rate` 1,00, citas fuera de su afirmación 33 → 24).
**Se adopta.** Margen modesto y una sola ejecución: es señal, no un techo.

- **Ganadas:** q06, q07, q09, **q12** (respondió con la cláusula que antes remitía: G3), **q26** (hueco
  ya no contradice la respuesta: G2).
- **Perdida:** q10 (hueco «no thresholds» con umbrales de ejemplo en [4]).
- **Correcciones del chat al subagente:** q03 → reject (última frase enuncia mal la condición para
  bajar de categoría); q22 → reject (el hueco «customer's own obligations» sugiere que la norma
  calla, y en ECSS el proveedor es cliente de su nivel inferior). q19 aprobada con nota.
- **Temas:** «Life cycle & reviews» (q07) y «Reuse & COTS» (q09) vuelven a tener entrada.

## 2. Lo que no movió (para `ARCHITECTURE.md` §7, no se arregla aquí)

1. **G1 sube el recall de las plantillas DRD (+0,15–0,17 en q17–q19) pero no las hace aptas:** q01,
   q17, q18, q27 siguen rechazadas: citan lo genérico (propósito, documentos aplicables) y omiten lo
   sustantivo, o vuelcan citas sin estructura (q17).
2. **Huecos que niegan lo que una NOTE o un handbook citado sí dice** (q05, q10, q29): G2 no basta
   cuando la cobertura está en texto informativo.
3. **Cita fuera de su alcance** (q13 seguridad → correcciones en vuelo; q02 menor).
4. **Lead-in colgante no cubierto por D3** (q19 «as follows:» seguido de otros requisitos).
5. **Meta-afirmaciones sin soporte** sobre el material («about 30 requirements», q18).
6. `partial` sin hueco declarado (q02).

## 3. Cierre del brief

`approve` importa las 13 con la clave nueva; `check` y `/examples` en la UAT. Registrar 13/26 como
medida vigente de la calidad del primer turno.
