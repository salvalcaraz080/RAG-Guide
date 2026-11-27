# S16 — LLMOps: resumen

> Resumen provisional (paso 2). Teoría de los siete artículos de la sesión 16 del máster (M6) y su
> lectura sobre RAG-ECSS. Pre-implementación: nada de lo que figura aquí como propuesta está
> validado en código. Rama `s16-llmops` desde `s15-llmops` (que espera al CI remoto de diciembre
> para entrar en `main`; las dos se mergean en orden).
>
> **Alcance:** operar el sistema con los ojos abiertos (seguridad, evaluación, regresión,
> observabilidad y coste) **antes** de exponerlo. El despliegue en cloud sigue siendo la sesión
> siguiente de M6, y exponerlo sigue siendo decisión de Salva.

---

## 1. Por qué LLMOps (art. 1)

El software clásico descansa sobre una garantía: **el mismo código se comporta igual**, y cuando
falla, falla con ruido. Un sistema con un LLM la rompe por los dos lados: cambia de comportamiento
sin commit (el proveedor actualiza el modelo, un cambio de una palabra en el prompt) y falla **en
silencio** (respuestas peores y factura mayor, todo en verde). El smoke test dice «está vivo», no
«es bueno».

Cuatro preguntas que el despliegue no responde: **¿es bueno?, ¿sigue siéndolo?, ¿es seguro?,
¿cuánto cuesta?** LLMOps es la disciplina de responderlas de forma medible; no es una herramienta.
El orden empieza por la seguridad: un sistema que no sabe decir «no lo sé» no es poco preciso, es
uno en el que no se puede confiar.

### Matices para producción

- **En un RAG con configuración versionada, la mayor parte del cambio sí está en el diff** (prompt,
  esquema, retrieval). Lo que cambia sin commit es el **modelo detrás de un alias** y el **fallback
  a otro proveedor** a mitad de tráfico. La tasa de fallback es una señal de degradación de primer
  orden.
- **En un corpus congelado no hay deriva de datos;** sí deriva la distribución de las preguntas.
- **La alerta de coste más barata es el límite de gasto en la consola del proveedor:** funciona
  aunque el sistema esté caído o mal instrumentado.

## 2. El suelo de seguridad (art. 2)

La seguridad es un eje distinto de la calidad: la calidad es la media cuando hay respuesta; la
seguridad es el suelo en los casos difíciles. **Ninguna métrica de acierto ve «no debería haber
respondido».**

- **Guardrails como código, no como frase en el prompt:** uno de entrada (alcance, inyección, datos
  sensibles) y otro de salida (estructura, fuentes que existen, valores razonables).
- **Tres caminos ante la incertidumbre:** responder; **abstenerse con honestidad** (safe-completion:
  decir qué falta); **escalar a un humano** cuando el caso es sensible o de alto impacto.
- **Compliance-by-design:** riesgo, transparencia, supervisión humana y trazabilidad se construyen
  dentro; casi todo coincide con lo que hace al sistema seguro y bueno.

### Matices para producción

- **La confianza autodeclarada por el LLM no es una señal de abstención:** está mal calibrada. La
  abstención debe nacer de evidencia determinista (qué recuperó el retrieval, qué superó la
  verificación).
- **Un juez LLM no es un guardrail en este sentido:** es probabilístico. No debe bloquear en línea
  (falsos positivos, coste y latencia en cada respuesta); su sitio es el monitor por muestreo o la
  evaluación fuera de línea.
- **Un guardrail también aplica a texto que no va al modelo pero se guarda** (comentarios de
  feedback): datos personales e **inyección diferida** si ese texto alimenta después un flujo con
  LLM.
- **Escalar a un humano exige que haya alguien que atienda la cola.** Donde el usuario es el experto
  que lee la fuente citada, el humano ya está en el bucle.
- **Regulación (UE, contrastado en nov. 2026):** el Reglamento de IA está modificado por el Digital
  Omnibus (en vigor desde el 27 de julio de 2026). Las obligaciones de transparencia del art. 50
  aplican desde el 2 de agosto de 2026; el régimen de alto riesgo se aplaza (diciembre de 2027 los
  sistemas del anexo III, agosto de 2028 los integrados en productos del anexo I). Verificar los
  específicos contra la fuente oficial al desplegar.

## 3. Evaluación: la vara (art. 3)

El ojo falla por tres motivos estructurales: se prueban los casos que el sistema ya domina, una
tirada de un sistema estocástico puede ser suerte, y sin línea base «mejor» no significa nada.

- **Golden set:** casos donde **se decide de antemano** qué es una buena respuesta, con dificultad
  variada y **al menos un caso de abstención**.
- **Harness:** lanza el set contra el sistema real (llamando al modelo), compara **mecánicamente** y
  agrega. **Testear** (código, mock, cada commit) y **evaluar** (modelo, real, a propósito) son dos
  cosas.
- La vara es tan buena como el criterio de quien la escribió, y **crece por donde el sistema falla
  en producción**.

### Matices para producción

- **Antes de fijar un umbral de regresión hay que medir el ruido** (N pasadas de la misma
  configuración). Un umbral por debajo del ruido da falsas alarmas, y las falsas alarmas enseñan a
  ignorar el rojo.
- **Si solo las respuestas buenas alimentan el golden set, la vara crece por donde el sistema ya
  acierta.** Los casos que valen son los fallos; la respuesta esperada la anota alguien
  independiente, no el usuario que se quejó.
- **El harness tiene que saltarse cualquier caché o catálogo de respuestas**, o mide lo guardado.

## 4. Regresiones y KPIs (art. 4)

Un prompt no es un módulo: es una instrucción global, y **su radio de impacto es el sistema
entero**. «He arreglado el bug» no implica «no he creado otros». Regression testing: tras cualquier
cambio (prompt, modelo, datos), se pasa el golden set entero y se compara con la ejecución
anterior, **guardando cada informe**. KPIs mínimos: acierto, tasa de alucinación, cumplimiento de
seguridad (abstiene cuando debe) y latencia. Los KPIs se mueven unos contra otros; la regresión
sobre todos a la vez hace visible el intercambio.

### Matices para producción

- **La comparación es caso a caso, no solo agregada:** un agregado plano puede esconder diez casos
  que empeoran y diez que mejoran. Un caso solo cuenta como regresión si falla de forma estable.
- **Un guardrail de salida esconde la alucinación al usuario y a la monitorización.** El KPI de
  alucinación es la tasa **antes** del guardrail (citas rechazadas, reparadas, reintentos por
  esquema).
- **Si el producto ya decidió el intercambio entre KPIs, la puerta lo codifica:** qué regresiones
  bloquean y cuáles solo informan.
- **El disparador de la regresión es la huella de lo que puede cambiar la salida**, no cada commit.

## 5. Observabilidad (art. 5)

La evaluación mira dentro (laboratorio, entradas propias); la observabilidad mira fuera (tráfico
real, siempre puesta, sin vara). Hacen falta las dos. Señales: **latencia p95**, **coste por
petición**, **tasa de error** y **señales de calidad y de usuario** (abstención, pulgares abajo,
reformulaciones). Dashboard más alertas. El **trace** dice dónde se fue el tiempo y el coste de
una petición. Lo observado vuelve al golden set (feedback loop). El `/health` sigue siendo barato y
tonto.

### Matices para producción

- **Sin registro persistente no hay observabilidad:** los logs del contenedor son efímeros. Un
  registro por petición sirve a la vez para monitorizar y para reconstruir por qué se respondió algo
  (trazabilidad).
- **Las alertas en tiempo real y los percentiles necesitan volumen.** Con poco tráfico, un p95 por
  hora no significa nada: lo correcto es un informe periódico, y la alerta inmediata solo para el
  coste.
- **Una subida de la abstención no siempre es deriva de datos:** puede ser un cambio propio (lo dice
  la huella) o preguntas fuera de alcance (señal de producto).
- **Guardar consultas tiene coste de privacidad:** retención definida desde el principio.

## 6. Coste, latencia y A/B (art. 6)

No todas las subtareas pesan igual: **modelo por tarea** (el grande solo donde la calidad lo
exige). **Caché multinivel** (embeddings, búsquedas, respuestas idénticas) e **higiene de
prompts**. Cada optimización es una apuesta a que la calidad sobrevive: pasa por la regresión.
Lo que el laboratorio no ve se prueba con **A/B** sobre una fracción del tráfico, cruzando calidad
y coste.

### Matices para producción

- **Una caché de respuestas necesita una clave de validez** sobre todo lo que cambia la salida, o
  sirve respuestas viejas en silencio. En un corpus normativo, la caché semántica sigue
  contraindicada.
- **El A/B necesita volumen para tener potencia estadística.** Sin él, la comparación emparejada
  fuera de línea sobre el golden set es el sustituto.
- **Recortar el prompt es un cambio de salida:** dispara la puerta como cualquier otro.

## 7. Dónde vive el modelo (art. 7)

Tres sitios: **API alojada** (por defecto), **local** (Ollama, llama.cpp: desarrollo y
prototipo) y **GPU propia** (vLLM, TGI: self-hosting de producción). Con una abstracción de
proveedor, el sitio es un backend intercambiable. Razones para self-hostear: **privacidad o
cumplimiento**, **control** (el modelo no cambia solo) y **coste a volumen**, con un punto de cruce
que el coste de operación desplaza a la derecha. Se pierde calidad de frontera y se gana superficie
operativa.

### Matices para producción

- **Cambiar de modelo no es solo cambiar la URL:** el prompt y el esquema están ajustados a un
  modelo; cambiarlo cambia la identidad de la salida y obliga a pasar la puerta. Los embeddings no
  se intercambian así: otro modelo obliga a re-embeber el corpus.
- **Casi todo el «control» se obtiene fijando el snapshot fechado del proveedor,** hasta que lo
  retira.

---

## 8. Lectura sobre RAG-ECSS

### Lo que ya existe

| Pieza | Estado |
|---|---|
| Suelo de seguridad | Guardrails de entrada como invariante; contrato tipado validado en código; citas verificadas por pertenencia **y literalidad**; abstención honesta (`out_of_domain`, `out_of_material`, `partial` con huecos tipados) nacida de evidencia, no de confianza autodeclarada |
| Evaluación | Golden set con anotación independiente; arnés de generación por el camino real de `/query`, 3 ejecuciones por consulta, artefactos inmutables con cabecera de comparabilidad; `quality.py`; verificación independiente ciega |
| Ruido | **Medido:** ~±0,03 global; una diferencia por debajo de ~0,05 no se distingue |
| Regresión | `compare.py` emparejado por consulta contra un criterio preregistrado; excepciones documentadas cuando el producto decide el intercambio |
| Huella de salida | La clave de validez del catálogo resume corpus, prompt, esquema, modelo y retrieval |
| Trace | `query_stages`, coste por llamada y `X-Request-ID`, en structlog |
| Caché | Catálogo exacto con clave de validez; caché semántica descartada |
| Modelo por tarea | Generación con Haiku; el resto del pipeline es determinista |

### Huecos

| # | Hueco | Pregunta |
|---|---|---|
| H1 | `LLM_MODEL=claude-haiku-5-5` y `gpt-6-luna`: si son alias, el proveedor cambia el modelo sin commit | ¿Sigue siendo bueno? |
| H2 | **Nada persiste por petición:** structlog va a la salida del contenedor. Sin registro no hay monitorización, ni tasa de fallback agregada, ni reconstrucción de una respuesta servida | ¿Sigue siendo bueno? / trazabilidad |
| H3 | Sin informe operativo: ni distribución de estados, ni KPI de alucinación antes del guardrail, ni coste agregado | ¿Sigue siendo bueno? / ¿cuánto cuesta? |
| H4 | Sin control de coste: ni tope en el sistema ni (por confirmar) límite en las consolas de los proveedores | ¿Cuánto cuesta? |
| H5 | **El golden set no tiene casos de abstención:** ninguna consulta espera `out_of_domain` ni `out_of_material`. Una regresión que responda de más pasaría en verde | ¿Es seguro? |
| H6 | **La referencia de generación es del 24 de oct.** (`gaps`); los defaults cambiaron después (reglas de pre-M6b, `clause_standard`). No hay línea base comparable con lo que se sirve hoy | ¿Es bueno? |
| H7 | La puerta existe como herramienta, pero **nada obliga a usarla** cuando cambia la huella | ¿Sigue siendo bueno? |
| H8 | Solo «Perfect» alimenta el golden set; los comentarios se guardan sin tratar y se exportan tal cual | ¿Es bueno? / ¿es seguro? |

## 9. Decisiones de la sesión

- **Sin Langsmith ni Logfire.** Un solo proceso de IA en un host: `query_stages` ya da el desglose,
  y una herramienta SaaS añade un tercero que recibe las consultas. **Disparador:** trazas entre
  varios procesos, o un equipo que opere sin acceso a los logs.
- **Registro persistente en Postgres (`request_log`), no Prometheus/Grafana.** Una fila por
  petición; dos servicios más para un usuario no compran nada. Guarda contenido (pregunta y
  respuesta servida) con **retención configurable**: sin contenido no se reconstruye una respuesta
  ni se puede muestrear para revisión.
- **Informe periódico, no dashboard en vivo.** Con nuestro volumen, los percentiles por hora y las
  alertas en tiempo real son ruido. **La única barrera inmediata es de coste:** tope diario en el
  sistema más límite de gasto en las consolas (acción de Salva). **Disparador del dashboard con
  alertas:** usuarios externos con volumen suficiente para que un percentil sea estable.
- **Modelos fijados a snapshot fechado** (H1). Cambiar de snapshot pasa a ser un cambio de huella.
- **La puerta de evaluación es por evidencia, no por ejecución en CI.** CI no tiene claves, ni
  `data/processed/`, ni minutos: no puede correr una pasada real. Comprueba otra cosa: que la
  identidad de salida actual coincide con la del **último registro de evaluación aceptado**,
  versionado en el repo. Si cambió, CI falla y dice qué hay que correr. La pasada se lanza en
  local con el arnés y `compare.py`.
- **Reglas de la puerta, codificando la prioridad de producto:**
  - **bloquean:** el recall condicionado y la abstención correcta (peor omitir que citar de más;
    la seguridad es el suelo); cualquier rechazo servido con citas; `verified` < 1,00;
  - **se toleran:** la latencia dentro del deadline de 120 s;
  - **informan:** coste y precisión de cita, dentro del margen preregistrado.

  Comparación emparejada por consulta, con el ruido medido como margen.
- **Casos de abstención en el golden set** (H5): `out_of_domain` y `out_of_material`, con la
  ausencia en el corpus **verificada por una sesión independiente**, como cualquier juicio.
- **El feedback negativo alimenta una cola de candidatos;** la respuesta esperada la anota el
  subagente independiente. **Los comentarios nunca entran en un workspace que lea un LLM** (son del
  usuario: datos, no instrucciones).
- **Sin escalado a un humano.** El ingeniero lee la cláusula citada antes de actuar. **Disparador:**
  el producto sirve a no expertos, o sus respuestas se usan como evidencia formal de cumplimiento.
- **Juez de soporte por cita: forma decidida, implementación aplazada.** Será una revisión por
  muestreo de `request_log` con un subagente independiente (suscripción, no API), nunca un paso en
  línea que bloquee. **Disparador:** tráfico real que muestrear (despliegue), o respuestas «Poor»
  sin señal determinista que las explique.
- **Moderación de toxicidad de los comentarios: aplazada.** Sin exposición pública no hay quien la
  necesite. **Disparador:** exposición pública.
- **A/B: no ejercitado.** Disparador: volumen externo con potencia estadística.
- **Self-hosting: no.** Disparador: un cliente que exija que las consultas no salgan de su
  infraestructura (confidencialidad contractual o control de exportación).
- **Art. 50 del Reglamento de IA:** se revisa en la sesión de despliegue (informar de que se habla
  con una IA; comprobar si aplica el marcado de texto generado).

### Briefs, una variable cada uno y en este orden

| # | Brief | Huecos | Coste real |
|---|---|---|---|
| 1 | Modelos fijados a snapshot (precondición: commit de cierre de S15) | H1 | ≈ 0 |
| 2 | `request_log`: registro persistente por petición, con retención | H2 | ≈ 0,003 USD |
| 3 | Informe operativo y tope diario de coste | H3, H4 | 0 |
| 4 | Casos de abstención: definición, métrica en el arnés y export a verificación | H5 | 0 |
| — | *Verificación independiente (chat, subagente)* | H5 | suscripción |
| 5 | Importación, línea base nueva (una pasada real) y registro de evaluación aceptado | H5, H6 | ~0,20 USD |
| 6 | Puerta de evaluación en CI por evidencia | H7 | 0 |
| 7 | Bucle de feedback: negativo → candidatos; comentarios fuera de los workspaces LLM | H8 | 0 |
