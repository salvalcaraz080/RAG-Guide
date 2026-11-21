# pre-M6b — Decisiones del brief 4: reglas de prompt para completitud, coherencia de huecos y remisiones

> **Se adopta:** 13 de 26 aprobadas, frente a un criterio de 12 o más, con todas las guardas en verde.
>
> Una sola pasada real: **0,353 USD**, dentro del tope de 0,50.
>
> | Partida | Coste |
> |---|---|
> | Generación de las 26 candidatas del catálogo | 0,075 USD |
> | Arnés de generación | 0,274 USD |
> | Respuesta en vivo de la UAT | 0,004 USD |
>
> Revisión y decisión del chat en `pre-M6b-brief-4-revision.md`. UAT en `pre-M6b-uat-4.md`.

---

## 1. Hecho

### Las tres reglas

Las tres reglas van en `app/prompts/query/system.md` y valen en los dos modos. El modo tipado
sigue siendo `system.md` más `gap_kinds.md`, y `off` queda igual sin el tipado.

| Regla | Número en el prompt | Qué pide |
|---|---|---|
| **G1** | 6 | Si la pregunta pide qué debe contener un documento, plan o plantilla, o una fuente citada es una lista o tabla de elementos requeridos, dar todos sus elementos. Si son demasiados, decirlo («the template defines N items; the main ones are:») en lugar de presentar una selección como completa |
| **G2** | 8 | Un hueco solo de lo que ninguna afirmación cubre; nunca la pregunta entera; de un aspecto cubierto en parte, solo la parte que falta |
| **G3** | 9 | Si una fuente remite a otra cláusula o documento que también está entre las fuentes, responder con ella y citarla, en lugar de listar la remisión en `not_found` |

Las reglas de voz pasan de 7 y 8 a 10 y 11. Nada en el código cita reglas por número.

### Roces con reglas existentes

- **G1 frente a la regla 5** («When you list requirements, do not present the list as exhaustive»).
  Leídas juntas parecían pedir lo contrario. No toqué la 5: G1 dice que completa la lista propia de
  una fuente y que no hace exhaustiva la respuesta sobre los estándares (cita a la regla 5).
- **G3 frente a la definición de `delegated` en `gap_kinds.md`.** Esa definición cubre que una fuente
  diga que otro documento lo especifica. G3 manda cuando el destino está entre las fuentes, con
  «instead of listing the reference in `not_found`». No toqué `gap_kinds.md`.

### Otros cambios

- **§0, insignia del rechazo.** Pasa a «Not found», con el tooltip «Nothing relevant in the passages
  retrieved for this question.».
- **Tests.** Regeneré el snapshot del prompt y los hashes de `test_history_equivalence`.
  - El test de recorte de historial tiene un presupuesto fijo de 4.900 tokens. El prompt creció 361
    tokens estimados, así que el recorte se adelantaba un turno.
  - Subí su presupuesto a 5.261 para conservar lo que el test fija: qué turnos se descartan.
- **`quality.py`.** Informa de una generación aún sin revisión: cuenta los casos sin concordancia.
  Lo hice para reportar los detectores antes de la parada.

---

## 2. Medida

### Tasa de aprobación: 13 / 26 (línea base 9 / 26)

**Incidencia con los veredictos.** El `verdicts.json` del workspace nuevo
(`data/catalog/review/20261121T201741Z/`) era una copia byte a byte del de la revisión del
20261106: las mismas 9 aprobadas, con notas sobre las respuestas viejas. Lo que hice:

1. Paré: ya había lanzado `approve` con ese fichero, así que restauré `catalog.json` desde la copia
   y no se importó nada.
2. Con tu indicación, reconstruí los veredictos a partir de `pre-M6b-brief-4-revision.md`: las 9
   viejas, sin q10, más q06, q07, q09, q12 y q26, que da 13. q03 y q22 siguen rechazadas, de
   acuerdo con tus correcciones.
3. Cada nota dice que viene del brief de revisión. **Las notas por caso de la revisión no llegaron.**
   La copia mala queda como `verdicts.copied-from-20261106.json`.

**Resultado:**

- **Aprobadas (13):** q02, q04, q06, q07, q09, q11, q12, q15, q19, q21, q23, q25, q26.
- **Ganadas:** q06, q07, q09, q12 (G3) y q26 (G2).
- **Perdida:** q10, por el hueco «no thresholds» con umbrales de ejemplo en [4].

### Guardas

Frente a la configuración `doc_pointers` de `generation_20261102-111935`, 87 ejecuciones (umbral del
brief 0,03):

| Guarda | Antes | Ahora | Resultado |
|---|---|---|---|
| Recall de cita condicionado | 0,84 | 0,86 (+0,02) | Pasa |
| Precisión | 0,86 | 0,85 (−0,01) | Pasa |
| Literalidad (`verified`) | 1,00 | 1,00 (0 no literales, 0 `modal_edit`) | Pasa |
| `needs_review` | 0 | 0 | Pasa |
| Citas fuera de su afirmación | 33 | 24 | — |
| Rechazos con citas | 0 | 0 | — |

**Coste de las reglas:** la mediana de latencia sube de 18,1 a 18,7 s y la de tokens de salida, de
4.373 a 4.736. El prefijo cacheado pasa de 3.401 a 3.662 tokens.

### Detectores sobre las 26 nuevas (se reportan, no deciden)

| Patrón | Antes | Ahora |
|---|---|---|
| P1 | 25 | 30 |
| P1 (template) | 16 | 17 |
| P2 | 12 | 14 |
| P2 (`in_corpus_not_injected`) | 4 | 5 |
| P3 | 0 | 0 |
| P5 | 0 | 0 |
| P6 | 0 | 1 (q17, la misma cita en afirmaciones seguidas) |

- **`delegated_to_indexed.injected`: sigue en 1 (q12).** q12 responde ya con M-ST-80, pero conserva
  un `delegated` para el «procedimiento detallado».
- **P1 no baja aunque el recall de las plantillas sube.** Concuerda con la revisión: G1 hace citar
  más, no mejor.
- **Falsos positivos en aprobadas:** 10 en P1, 6 en P2 y 1 en P2 `in_corpus_not_injected` (q15),
  que antes no tenía ninguno.

### Estados

- De `partial` a `answered`: q17, q11 y q25.
- De `answered` a `partial`: q10 y q02.

### Por caso

Las razones del chat están en `pre-M6b-brief-4-revision.md` §1–2; los ids de lo que no se movió, en
`ARCHITECTURE.md` §7.

---

## 3. Parado y pendiente

- **Notas por caso de esta revisión.** El fichero que llegó era el antiguo. Si existen, conviene
  guardarlas en `verdicts.json`; el catálogo no depende de ellas.
- **Un *lead-in* cuyos ítems no están en el chunk inyectado** (q17 en vivo, «…pointing to topics in
  the body of the manual by:»): D3 no puede completarlo sin inventar. Es troceado, no composición.
- **Lo que no movió.** Va a `ARCHITECTURE.md` §7: plantillas DRD, huecos frente a NOTE o handbook,
  citas fuera de alcance, *lead-ins* no cubiertos, meta-afirmaciones y `partial` sin hueco.
- **Merge a `main`:** lo hace Salva.
