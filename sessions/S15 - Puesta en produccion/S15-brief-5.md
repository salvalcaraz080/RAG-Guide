# S15 — Brief 5: cómo leer una respuesta

> Rama `s15-llmops`, después del brief 4. **Sin push hasta diciembre.** **Coste real: 0.**
> Contexto: `S15-resumen.md` §2 (matices) y §7 (H9). Es el último brief de S15.

## Objetivo

Que el ingeniero sepa interpretar lo que recibe: qué significa cada estado y cada hueco, qué
garantiza una cita verificada y, sobre todo, **qué no garantiza**. Y que esa documentación no se
pudra cuando cambie el contrato.

## Decisiones

| # | Decisión | Porqué |
|---|---|---|
| D1 | **Una sección «How to read an answer» dentro de la página About** (`ABOUT_PAGE` en `frontend/presentation.py`), después de «How an answer is made». **No** se añade una página ni una entrada de navegación nueva | La navegación ya ocupa tres filas a 390 px (`ARCHITECTURE.md` §7). About ya es la página de «qué es y qué no es» |
| D2 | **Contenido, en inglés, breve y escaneable.** Una entrada por concepto, en una o dos frases, con el mismo vocabulario y los mismos iconos que el render (CC los toma del código, no los inventa). Mínimo: (a) **la insignia de estado**: qué significa cada valor que el usuario puede ver; (b) **`[n]` y el panel de fuentes**: el verbatim es el texto del estándar, y la autoridad, normativo (requisito) o informativo (handbook), cambia cuánto pesa; (c) **≈ y «Needs review»**; (d) **los huecos**: «What I could not find in the passages retrieved for this question» significa que la búsqueda no lo trajo, **no** que el estándar no lo diga; una premisa contradicha; una remisión a otro estándar; (e) **los avisos de degradación** que llegan al usuario, en una frase cada uno o agrupados por familia (tope alcanzado, una comprobación que no pudo correr); (f) **las valoraciones** (Poor / Could be better / Perfect): para qué sirven | Hueco H9. Sin esto, la UI comunica más certeza de la que el sistema tiene |
| D3 | **La frase que no puede faltar**, con este sentido (CC la redacta): *a verified quote is word-for-word text of the clause it cites; it does not prove that the clause supports the sentence it is attached to — read the quoted text before relying on the statement.* Y una segunda, de dominio: *the assistant does not know your project's tailoring: whether a requirement applies to your project depends on the applicable requirements and tailoring agreed in your contract* | El primer límite está medido (`ARCHITECTURE.md` §7, «Soporte de una afirmación por su cláusula»). El segundo es cómo funciona ECSS: los requisitos se adaptan (*tailoring*) por proyecto, y un ingeniero que lo olvida se equivoca con una respuesta correcta |
| D4 | **Corregir «How an answer is made» §3 (Check)**, que hoy dice dos cosas que ya no son verdad o se quedan cortas: «What the indexed standards do not cover is listed apart» (desde pre-M6b el hueco es de lo recuperado, no del corpus) y que la comprobación de citas, sin el matiz de D3, se lee como verificación de la respuesta entera | Es la misma honestidad que la redacción del hueco de pre-M6b. Una página About que contradice al render es documentación que miente |
| D5 | **La guía no se pudre: un test de contrato.** Para cada valor de `Status`, `GapKind` y `QuoteVerdict` que el usuario puede ver, y para cada `DegradationKind` que se muestra en producción, el test comprueba que la guía lo explica (por la etiqueta visible o por un mapa explícito valor → entrada de la guía, lo más simple que funcione). Si un valor no se muestra nunca al usuario, va a una lista de exclusión con el motivo | El art. 2: automatizar lo que se puede pudrir. Un valor nuevo en el contrato sin explicación en la guía pone el CI en rojo |
| D6 | **`description` en los campos del contrato** (`app/schemas/query.py`): `status`, los huecos, el veredicto de cita, `degradations`, `served_from` y los que el contrato público tenga sin ella. Una frase cada uno, para quien integra, visible en `/docs`. Los enums Literal llevan la lista de valores con su significado | OpenAPI documenta la forma; la semántica va en el `description` y viaja en el mismo commit |
| D7 | **Remate del brief 4:** el timeout del cliente pasa a ser `REQUEST_DEADLINE_SECONDS` + la cota de los guardrails (la de la moderación: intentos × `OPENAI_REQUEST_TIMEOUT_SECONDS`, con las esperas entre reintentos) + 15 s. Se calcula a partir de las constantes, no se escribe a mano. Actualizar el test de `config.py` y `ARCHITECTURE.md` §3 | Con los guardrails fuera del deadline, el peor caso del servidor (≈150 s) supera hoy los 135 s del cliente |

## UAT (por CC)

1. **Capturas de About** (claro y oscuro a 1440 px, claro a 390 px) con la sección nueva y la §3
   corregida. El texto completo de la sección, en `S15-uat-5.md`, para que el chat juzgue el
   contenido.
2. **Coherencia con el render:** por cada concepto de la guía, una respuesta (del catálogo o de los
   fixtures de UI, sin coste) donde aparezca, con captura recortada: estado `partial`, un hueco de
   cada tipo que exista en los fixtures, ≈ o «Needs review» si hay ejemplo y un aviso de
   degradación. Lo que no tenga ejemplo se lista como tal.
3. **D5 discrimina:** añadir un valor falso a `GapKind` en local hace fallar el test; se revierte.
4. **`/docs`:** captura del esquema de `QueryResponse` con las descripciones.
5. **D7:** el test del timeout derivado con los valores por defecto, y el número resultante.
6. Registros de UAT como `pending`, que juzga el chat.

## Entregables

- `S15-decisions-5.md` y `S15-uat-5.md`.
- `ARCHITECTURE.md` §4 (About y el test de D5) y §7 (quitar lo que se cierre). Una entrada en
  `CHANGELOG.md`.
- **Un commit** en `s15-llmops`, sin push.

## Qué NO hacer

- No cambiar el render de las respuestas, solo la página About.
- No añadir onboarding, tooltips ni ayuda contextual en la vista de respuesta: si hace falta, es
  otra decisión.
- No tocar prompt ni retrieval (la clave del catálogo no debe cambiar).
