# pre-M6b — Calidad del primer turno · Consolidado

> Sesión corta del proyecto, antes de M6. Cinco briefs (1, 2, 2b, 4; el 3 se absorbió en el 2).
> Rama `pre-m6b-calidad`, pendiente de merge a `main`. Coste real ≈ 0,37 USD (casi todo el arnés
> de generación del brief 4). Medida: **tasa de aprobación de los 26 primeros turnos del golden set**
> por revisión independiente más el juicio del chat.
>
> **Resultado: 9/26 → 13/26, adoptado** (criterio preregistrado ≥ 12, guardas en verde). Las
> correcciones deterministas llevan P3, P5 y P6 a 0 sin coste. Las plantillas DRD siguen siendo el
> problema abierto.

---

## 1. Qué se construyó

| Brief | Qué | Resultado |
|---|---|---|
| 1 | Instrumento: detectores P1, P2, P3, P5, P6 sobre lo guardado, con concordancia con la revisión | P3, P5, P6 y P2 de retrieval son fiables. P1 solo orienta: marca 7 aprobadas, porque qué omisión importa depende de la pregunta |
| 2 | Refinamiento determinista tras `verify`: remisión dentro del corpus, sublista verbatim tras una frase introductoria colgante, cita repetida oculta, encabezado honesto del hueco | P3, P5 y P6 a 0. Citas, estados y métricas idénticos. **Reaplicado sobre lo guardado: sin regenerar** |
| 2b | Rechazo honesto, remisión duplicada oculta, «document» en la remisión | Sin coste |
| 4 | Tres reglas de prompt: G1 completitud de listas, G2 huecos coherentes, G3 responder con la fuente presente en lugar de remitir | **13/26.** Recall +0,02, precisión −0,01. Latencia +0,6 s de mediana |

## 2. Lo que cambió respecto al resumen

| Resumen | Implementación |
|---|---|
| Brief 3 para la redacción del hueco | Era una cadena: entró en el 2 |
| P2 se arregla con la redacción | La redacción lo hace honesto, no útil. q20 y q24 piden **retrieval**: fuera de la sesión |
| G1 haría aptas las plantillas DRD | Sube su recall (+0,15–0,17) pero ninguna pasa la revisión: **citar más no es citar mejor** |
| La revisión mide solo el brief 4 | También detectó la deuda siguiente (§4) |

## 3. Aprendizajes (candidatos a la Guide)

1. **El sistema sabe qué recuperó, no qué contiene el corpus.** El hueco y el rechazo dicen «not
   found in the passages retrieved», nunca «not in the standards». 4 de 20 huecos estaban en el
   corpus.
2. **Una remisión a un documento indexado tiene tres lecturas,** según dónde esté su destino: en
   contexto (es un fallo de generación: regla G3, q12 ganada), no inyectado (es un fallo de
   retrieval) o fuera del corpus (es una remisión de verdad). Se sirve como remisión **dentro del
   corpus**, porque la remisión es contenido normativo.
3. **Refinar lo que se muestra, nunca lo que se afirma, y hacerlo reaplicable sobre lo guardado.** Un
   paso determinista tras la validación (completar con verbatim, ocultar repeticiones, reetiquetar)
   se mide a coste cero sobre respuestas guardadas, porque la composición vieja reprodujo byte a byte
   lo servido.
4. **Detectores frente a revisión humana: medir su concordancia antes de usarlos.** Un detector léxico
   de cobertura (P1) encuentra todos los rechazos y también marca aprobadas: sirve como checklist, no
   como puerta.
5. **Citar más no es citar mejor.** Una regla de completitud sube el recall y no la aptitud: los
   rechazos pasaron de omitir a volcar lo genérico.
6. **Un catálogo con huella sobre el prompt se vacía al cambiar el prompt.** La re-revisión es a la
   vez la medida y el repoblado: planificarlas juntas.

**De proceso (no a la Guide):** un nombre de salida único por revisión. Reutilizar la ruta del
puente subió los veredictos viejos; CC lo detectó y paró.

## 4. Abierto y deuda (en `ARCHITECTURE.md` §7)

- **Plantillas DRD** (q01, q17, q18, q27): citan lo genérico y omiten lo sustantivo. Es la próxima
  palanca de calidad; probablemente pide estructura (la plantilla como unidad), no más prompt.
- **Huecos que niegan lo que dice una NOTE o un handbook citado** (q05, q10, q29).
- **Cita fuera de su alcance** (q13), meta-afirmaciones sin soporte (q18) y `partial` sin hueco (q02).
- **D3 no completa una lista que el troceado dejó en otro chunk** (q17, q19).
- **Retrieval de q20 (fila de la matriz R.2) y q24 (DRD del SCF).**
- La medida vigente es **13/26**, de una sola ejecución.
