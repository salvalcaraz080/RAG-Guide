# S16 — LLMOps · Consolidado

> Sesión 16 del máster (M6), siete artículos. **Alcance: operar el sistema con los ojos abiertos
> antes de exponerlo:** seguridad, evaluación, regresión, observabilidad y coste. El despliegue en
> cloud tiene sesión propia en M6, después de esta. Exponerlo sigue siendo decisión de Salva.
>
> **Ocho briefs** (1, 1b, 2–7) y un commit de cierre pendiente (`S16-closing`: registros
> `S16-7-*` a `ok`). Rama `s16-llmops` desde `s15-llmops`, **sin push hasta diciembre** (minutos de
> Actions): se mergean en orden, S15 primero.
>
> **Coste real ≈ 0,31 USD**, casi todo en una sola pasada del arnés (brief 5). **Suite:** 2.163
> pasados. **Clave de salida sin cambio** (`cc22cc5ed0afcc6c`) en toda la sesión, ahora registrada
> como **evaluación aceptada**.

---

## 1. Qué se construyó

| Brief | Qué | Resultado medido |
|---|---|---|
| 1 · 1b | **Modelos fijados a snapshot**; aviso `model_not_pinned`; retirada de un snapshot documentada como cambio de huella | Los dos nombres ya eran snapshots sin fecha. Probado **con control**: un alias conocido del mismo proveedor sí se resuelve a nombre fechado; estos no. Nada cambia |
| 2 | **`request_log`:** una fila por `/query` (en vivo, catálogo o error) con traza, recuentos de cita **antes de reparar**, identidad de salida y la respuesta servida; escritura degradable; API solo `INSERT`; retención de 90 días con purga manual | Reconstrucción por `request_id` exacta. Escritura 15–25 ms. La UAT encontró que el log de un fallo de escritura volcaba pregunta y respuesta enteras |
| 3 | **Informe operativo** por identidad de salida, con N en cada percentil y seis avisos; **tope diario de coste** (503 `budget_exhausted` antes de cualquier proveedor; el catálogo sigue sirviendo); la API lee una vista con la suma, no la tabla | Los intentos fallidos pasan a tener coste: sin eso, un bucle de salidas inválidas era invisible para el tope |
| 4 | **Conjunto de abstención** aparte (9 casos, 3 estratos) con regla mecánica por estrato; sección en el arnés; guarda bloqueante en `compare.py`; workspace ciego `ABSENCE.md` con `check` | Workspace sin ninguna palabra que delate el resultado esperado |
| — | **Verificación ciega** (chat): 7 sesiones independientes, una por caso | 7 de 7 confirman su estrato; 27 de 27 citas literales |
| 5 | **Línea base vigente** y **evaluación aceptada** (`accepted.json`: identidad con sus componentes, artefacto, métricas) | Golden set v3 + abstención: recall 0,87, precisión 0,85, `verified` 1,00, **abstención 0,96**, 0 `answered`; 18,9 s de mediana; 0,0030 USD por turno |
| 6 | **Puerta por evidencia:** `accepted.py gate` en CI sin base ni red; `accepted_by` vacío = cerrada; aviso de arranque y de `ops_report` si la identidad servida no es la aceptada; citas fuera de su afirmación juzgadas por **tasa** | Cada componente que se toca se nombra exactamente en el rojo. `accepted_by` lo rellenó Salva: el clasificador de CC se negó a escribir una aceptación humana |
| 7 | **Bucle de feedback:** las negativas (en vivo y del catálogo) se exportan como candidatas con su `output_key`; el comentario va aparte como texto no confiable; los generadores de workspaces rechazan lo que viene del feedback | Un comentario con una instrucción inyectada solo aparece en su fichero |

## 2. Lo que cambió respecto al resumen

| Resumen | Implementación |
|---|---|
| Los modelos se fijan a snapshot fechado | Ya eran snapshots, sin fecha. La regla de arranque pasa a «fechado **o** en una lista de snapshots sin fecha verificados», o avisaría siempre con la configuración correcta |
| Línea base sobre el golden set v2 | El repo tiene la v3 (29 consultas); medirla es lo comparable con la puerta. Coste 0,31 frente a 0,20 USD |
| El juez de abstención: `out_of_material` | El prompt dice que una fuente relevante da `partial`, no rechazo. La regla de `out_of_corpus` acepta `partial` con hueco; la de `false_premise` exige el tipo de hueco, no el texto |
| La puerta compara el modelo de embeddings con el del golden set | El golden set no lo declara; se compara el default del código |
| La aceptación la escribe el chat | La escribe Salva aplicando el veredicto del chat |
| Los comentarios «nunca entran en un workspace LLM» | Forzado en código: un guarda compartido rechaza cualquier campo `comment` y cualquier ruta bajo `data/feedback/` |
| Criterio de citas fuera de su afirmación: «deben bajar» | Por tasa (+1 punto como máximo). El recuento daba rojo con la misma tasa |

## 3. Aprendizajes (candidatos a la Guide)

1. **La garantía «mismo código, mismo comportamiento» se rompe en un LLM, pero no entera.** Con la
   configuración versionada, casi todo cambio está en el diff. Lo que cambia sin commit es el
   modelo detrás de un alias y el fallback. **La prueba de que un nombre es un snapshot necesita un
   control:** que el proveedor devuelva el nombre pedido no prueba nada si nunca devuelve otro.
2. **La abstención nace de evidencia, no de confianza autodeclarada.** Y **la regla de acierto lee
   campos tipados, no texto.** El fallo de `a08` lo demuestra: el texto negaba la premisa, pero el
   hueco tipado decía «no encontrado». Quien lee solo los huecos entiende que eso podría existir.
3. **Un conjunto de abstención aparte del golden set,** con tres estratos (fuera de dominio, fuera
   del corpus, premisa falsa) y regla mecánica por estrato. La regresión peligrosa es `answered`
   sobre algo que el corpus no dice, y ninguna métrica de acierto la ve.
4. **Lo que «no está en el corpus» lo verifica una sesión ciega,** que no sabe qué se espera. Las
   preguntas no se reescriben: la que falla la verificación se cae.
5. **El KPI de alucinación se mide antes del guardrail.** Un guardrail que repara limpia la salida y
   esconde que el modelo empeoró.
6. **Sin registro persistente no hay observabilidad.** Una fila por petición sirve a la vez para
   monitorizar y para reconstruir. Su escritura es degradable, nunca bloquea la respuesta, y su
   log de error **no puede llevar la sentencia**: el driver mete los parámetros, es decir, el
   contenido.
7. **Con poco volumen, informe periódico con N, no dashboard.** La única barrera inmediata es la de
   coste: tope propio **más** límite de consola, que cubre lo que el tope no ve (arnés, clave
   filtrada, sistema caído). **Un intento fallido también cuesta.**
8. **Mínimo privilegio para leer un agregado: una vista.** La API lee la suma del gasto sin poder
   leer ninguna fila.
9. **La puerta de evaluación comprueba evidencia, no la produce.** CI no tiene claves, datos ni
   presupuesto para una pasada. Recalcula la identidad de salida desde el código y la compara con
   la última evaluación **aceptada**, nombrando qué componente cambió. **Una evaluación registrada
   no es una aceptada.**
10. **La identidad que ve CI no es la que se sirve.** Una variable de entorno cambia la salida sin
    pasar por CI: el arranque y el informe avisan cuando la identidad servida no es la aceptada.
11. **Criterios de regresión por tasa, no por recuento,** o castigan el volumen.
12. **La vara crece por los fallos.** Las valoraciones negativas son las candidatas que valen; la
    respuesta esperada la anota alguien independiente.
13. **El texto libre de usuarios es una vía de inyección diferida** cuando alimenta después un flujo
    con LLM. Se aísla en origen y los generadores lo rechazan en código.

**Del máster, no ejercitado aquí** (entra en la Guide como nodo de decisión): escalado a un humano,
A/B en producción, modelo por tarea, self-hosting y su punto de cruce, trazado con una herramienta
SaaS, dashboard con alertas en tiempo real, moderación de comentarios.

**De proceso (no a la Guide):**
- Una aceptación humana no la escribe un agente. El clasificador de CC se negó, y el chat tampoco
  la rodeó: la aplicó Salva.
- Las verificaciones ciegas corren en paralelo, una sesión por caso; se comprueba con `diff` que no
  tocaron nada más que su respuesta.
- Una corrección pequeña de un brief ya entregado va como remate en el siguiente, no editando el
  entregado.

## 4. Abierto y deuda

- **`a08`** (premisa falsa tipada como `not_in_material`, 1 de 3): debilidad conocida. Disparador:
  que se repita en la próxima pasada o en tráfico real. No es estable, así que la guarda no lo
  protege.
- **Precisión de `multi_turn` (q10, q14) y q26:** se vigila en las próximas pasadas.
- **Juez de soporte por cita:** forma decidida (muestreo de `request_log` con un subagente, nunca un
  bloqueo en línea); se implementa con tráfico real que muestrear.
- **Moderación de comentarios:** con la exposición pública.
- **Importador de veredictos del feedback:** con el primer lote real.
- **Límites de consola:** acción de Salva (RUNBOOK §18).
- **Remoto del CI** (diciembre): ahora incluye el paso `Evaluation gate`.
- **Para la sesión de despliegue:** auth, rate limiting, réplica única o sesiones compartidas,
  gestor de secretos, backup de `feedback` **y de `request_log`**, `data/processed/` como artefacto
  de release, y el art. 50 del Reglamento de IA (informar de que se habla con una IA; comprobar si
  aplica el marcado).
- **Alertas por correo** (decidido al cierre, 27-11): se montan en el entorno de despliegue, no en
  Windows. Inmediatas, como mucho una por tipo al día: tope diario alcanzado, respuesta del
  fallback, identidad de salida no aceptada y una ráfaga de errores (≥ 3 en 10 min). Además, el
  informe operativo cada semana y el día que tenga avisos. Todo sale de `request_log`, sin tocar la
  API. Avisos de las consolas de los proveedores al 50 % y al 100 %, aparte.
