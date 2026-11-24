# S15 — Puesta en producción: resumen

> Resumen provisional (paso 2). Teoría de los seis artículos de la sesión 15 del máster (M6) más su
> lectura sobre RAG-ECSS. Pre-implementación: nada de lo que figura aquí como propuesta está validado
> en código. Rama `s15-llmops` desde `main` (`1365769`).
>
> **Alcance real de S15: desplegable y operable, no desplegado.** La evaluación, la observabilidad,
> el safety y el control de coste en producción (LLMOps propiamente dicho) son de S16. El
> despliegue en cloud va en una sesión propia de M6 **después de S16**: exponer el sistema sin la
> monitorización y el control de coste de S16 sería operarlo a ciegas. Exponerlo sigue siendo una
> decisión de Salva.

---

## 1. Producción es un conjunto de promesas (art. 1)

Producción no es un sitio. Es un estado en el que el sistema tiene que cumplir cuatro promesas:

1. Arranca igual siempre, en cualquier máquina y sin conocimiento tribal.
2. Sobrevive a que una pieza falle: degrada con criterio en vez de caerse.
3. Lo puede operar alguien que no lo escribió.
4. Es seguro por defecto, porque en cuanto es alcanzable desde fuera deja de estar en un entorno de confianza.

Las cuatro se pueden cumplir en un servidor bajo la mesa y romper en la nube.

**La primera decisión de diseño es qué pieza mira a la calle.** El servicio que custodia la clave del
LLM no es público nunca, por dos razones: exponerlo es exponer la factura, y quien le hablara
directamente se saltaría las reglas de negocio (quién pide, cuánto, con qué límites). Solo el backend
público recibe al usuario por HTTPS. El servicio IA y las bases de datos viven en una red privada, y
la frontera se cruza solo por HTTP interno autenticado.

**Las capas pasan a ser unidades de despliegue**, cada una construida, versionada y desplegada por
separado. Sin fragmentar más de lo que el sistema pida: cada servicio de más se paga entero.

### Matices para producción

- **Una quinta promesa, propia de un sistema LLM: la calidad se sigue midiendo.** Un sistema LLM
  puede cumplir las cuatro promesas y degradarse sin que falle nada: un cambio del proveedor o del
  prompt empeora las respuestas con todo en verde. Es materia de S16.
- **El fondo de la frontera es el control de coste.** Garantiza que hay una puerta (auth y rate
  limit) antes de cualquier petición que gaste tokens. La clave filtrada es un caso particular.
- **El token de servicio entre capas es secundario en un solo host.** La red privada de Compose
  hace casi todo el aislamiento. El token importa con red compartida o con varios clientes internos.

## 2. Documentar para tres lectores (art. 2)

Reproducible no es operable. La documentación mala nace de escribir un documento para nadie en
particular. La pregunta correcta es quién lo lee y en qué momento:

| Lector | Momento | Documento |
|---|---|---|
| Desarrollador o integrador | Mientras construye | Técnica: arquitectura, contrato, datos |
| Operador | Durante una incidencia | Runbook: síntoma → qué mirar → comando → qué esperar → a quién escalar |
| Usuario | Mientras usa el sistema | Cómo interpretar lo que devuelve |

**Lo que se puede pudrir se automatiza** (OpenAPI desde Pydantic, diagramas como código). A mano
solo se escribe lo que ninguna herramienta genera: el porqué (registro de decisiones) y el runbook.
**El runbook es una lista para el pánico, no un manual.** La documentación de usuario enseña a leer
el resultado: «no tengo datos suficientes» es el sistema comportándose bien.

### Matices para producción

- **OpenAPI documenta la forma, no la semántica.** Qué significa cada valor de un enum va en el
  `description` del campo: vive en el código y viaja en el mismo commit.
- **Un sistema LLM tiene un cuarto lector: quien mantiene la calidad.** Por ejemplo, quien cambia de
  modelo y necesita saber cómo volver a medir antes de desplegar.
- **En un RAG, la documentación de usuario tiene que declarar qué garantiza la verificación y qué
  no.** Si la validación es de pertenencia y literalidad, una cita verificada no prueba que respalde
  la afirmación. El usuario que actúa sobre la respuesta tiene que saberlo.

## 3. Partir en servicios (art. 3)

Cada frontera cobra un peaje permanente: un salto de red que puede fallar, un contrato que mantener,
dos despliegues que coordinar y más superficie de fallo. Solo se paga si compra alguno de cuatro
ejes: **lenguaje distinto, escalado independiente, ritmo de cambio distinto o frontera de
seguridad.** Dos piezas que comparten lenguaje, datos y ritmo van juntas. Un servicio nuevo no
acelera un proceso lento.

**El contrato es la frontera hecha código:**
- versionado desde `/v1/`;
- payloads tipados;
- los errores como parte del contrato (422 entrada inválida, 401 credencial incorrecta, 503 dependencia caída).

**Síncrono hasta que duela**, con timeouts. Se pasa a asíncrono (cola, id del trabajo, polling o
webhook) cuando la latencia o la concurrencia lo exigen.

### Matices para producción

- **Tres resultados, no dos:** éxito, **éxito degradado** y error. En un sistema LLM el degradado es
  el más frecuente: contenido parcial, fallback activado o huecos declarados. Si el contrato no lo
  modela, el cliente no distingue una respuesta completa de una a medias.
- **El timeout es un presupuesto de extremo a extremo.** Con varias capas de reintento, si el
  cliente corta antes que el servidor, el servidor sigue gastando tokens en una respuesta que nadie
  recibe. El deadline acota los reintentos.
- **Señal disparadora de lo asíncrono:** una petición más larga que el timeout de un proxy o
  balanceador intermedio (suelen ser 60 s), o saturación por concurrencia.

## 4. Contenedores (art. 4)

«En mi máquina funciona» es una confesión: lo que hace funcionar el sistema está en la máquina, no
en el código. La imagen se lleva el runtime, las librerías y la configuración. Tres hábitos:

- dependencias antes que el código (caché de capas);
- imagen slim;
- healthcheck (listo, no solo arrancado).

**Los secretos nunca van en la imagen:** se inyectan al arrancar, y en el repo solo vive
`.env.example`. En Compose, solo el servicio público publica puerto; el resto se encuentra por
nombre en la red interna, y el orden de arranque se fija con healthchecks. **Un contenedor da
reproducibilidad, no corrección**, y los datos van en un volumen persistente.

### Matices para producción

- **«La misma imagen en todos los entornos» exige construir una vez y promover.** Los tags flotantes
  (`latest`) rompen la garantía.
- **Las variables de entorno no son el mejor sitio para un secreto:** se ven con `inspect` y en
  `/proc`, y acaban en volcados y logs. En un solo host son aceptables; en producción real se usan
  secretos montados como fichero o un gestor de secretos.
- **En un RAG, la base vectorial poblada es parte del artefacto desplegable.** El volumen garantiza
  que los datos sobreviven a un redeploy, no que se puedan reconstruir en otra máquina. Hace falta
  poder repoblarla de forma determinista desde artefactos versionados (embeddings precalculados),
  sin volver a llamar al proveedor.

## 5. CI/CD sin llamar al modelo (art. 5)

**CI no llama al modelo.** Rompe el determinismo (tests intermitentes que enseñan a ignorar el
rojo), el coste (la factura crece con los commits) y la velocidad. **Testear el código no es
evaluar el modelo.** CI comprueba lo que rodea al modelo con respuestas fijas y contract tests:
construcción del prompt, parseo, salida malformada, manejo de errores y contrato. **El smoke test,
tras desplegar, es escaso y real:** responde si el despliegue funciona de punta a punta. Una imagen
y tres entornos (12-factor): solo cambia la configuración. Los secretos viven en el gestor de la
plataforma y no aparecen en los logs.

### Matices para producción

- **Un cambio de prompt es un cambio de código que un CI mockeado no ve.** El pipeline de un sistema
  LLM necesita una puerta de evaluación disparada por la huella de lo que afecta a la salida
  (prompt, modelo, esquema, configuración de retrieval), no por cada commit. Es materia de S16.
- **Los mocks escritos a mano se desfasan del proveedor.** Las fixtures grabadas de salidas reales
  son igual de deterministas y tienen la forma del mundo.
- **CI sin credenciales reales es la prueba de que el mock es completo:** si la suite pasa sin
  claves, ningún test sale a la red.
- **El smoke test no puede usar una pregunta que sirva una cache o un catálogo.** Si la sirven,
  pasa en verde sin haber llamado al modelo.
- **Tres entornos es una simplificación.** Sin usuarios externos, staging no compra nada.

## 6. Despliegue en cloud (art. 6)

**La herramienta más simple que resuelva el problema:** un PaaS de contenedores para pocas capas.
Kubernetes se justifica con muchos servicios, equipos grandes o un escalado fino. **La frontera en
redes reales:** solo lo público tras HTTPS, con el servicio IA y los datastores en red privada y
los secretos desde el gestor de la plataforma. **El healthcheck es barato y no llama al modelo:**
pagaría en cada latido y la plataforma reiniciaría la instancia cada vez que el proveedor tosiera.
Trampas propias del cloud: la persistencia (disco gestionado con backups) y el arranque en frío y
la región.

### Matices para producción

- **Liveness y readiness tienen alcances distintos.** El liveness no comprueba dependencias: un corte
  de la base reiniciaría todas las instancias a la vez, un fallo en cascada provocado por el
  healthcheck. El readiness sí las comprueba, porque solo retira la instancia del tráfico.
- **Los datos derivados se reconstruyen; los primarios necesitan backup.** Los vectores se pueden
  regenerar si los embeddings son un artefacto versionado. El feedback, las sesiones y lo que
  generen los usuarios, no.
- **Trampa de réplicas:** un PaaS escala o reinicia instancias por su cuenta. Cualquier estado en
  memoria (sesiones) se rompe en silencio con dos réplicas.

---

## 7. Lectura sobre RAG-ECSS

### Lo que ya existe

| Pilar | Estado |
|---|---|
| Frontera | Corte Streamlit \| FastAPI ya hecho. Lo justifican el ritmo de cambio y la seguridad, no el lenguaje. La API además es superficie de producto (la consumen los arneses). **Decidido: no se añade capa de negocio; Streamlit es lo público, y FastAPI y Postgres son privados** |
| Contrato | `/api/v1/` tipado con Pydantic; errores tipados (422, 502 LLM, 503 retrieval, 403 feedback en modo evaluación); éxito degradado modelado (`status`, huecos tipados, `degradations`) |
| Imagen | Build multi-stage sobre slim, usuario no root, dependencias antes que el código, healthcheck, `.env` excluido de la imagen e inyectado al arrancar, volumen con nombre para Postgres, Postgres en `127.0.0.1` |
| Tests | Suite de contrato mockeada sin red, separada de `real_llm` |
| Evaluación | Arneses con huellas, `quality.py`, revisión independiente. La **huella de validez del catálogo** ya funciona como señal de que la salida pudo cambiar |
| Sincronía | Síncrono, con una mediana de ~13 s, un usuario y un servidor async: correcto |

### Huecos

| # | Hueco | Promesa |
|---|---|---|
| H1 | La API publica `8000` y el front `8501` en todas las interfaces: la pieza con la clave queda alcanzable desde la red local sin auth | Seguro |
| H2 | Solo existe la forma de desarrollo de Compose (`--reload`, mounts del código); la de producción vive en un comentario | Arranca igual |
| H3 | La base no se puede reconstruir en una máquina nueva: migraciones e ingesta corren desde el host | Arranca igual |
| H4 | `uv:latest` sin fijar en el Dockerfile | Arranca igual |
| H5 | La API conecta como superusuario con las credenciales por defecto | Seguro |
| H6 | No hay runbook de operación; `ARCHITECTURE.md` es referencia y porqué, no una lista para incidencias | Operable |
| H7 | No hay CI; la suite depende de que CC la corra | Arranca igual |
| H8 | Sin deadline de extremo a extremo: hasta 12 llamadas a proveedor en el peor caso (44 s medidos), y el timeout del cliente no está alineado con él | Sobrevive |
| H9 | El usuario no sabe leer estados, huecos y degradaciones, ni qué garantiza una cita `verified` y qué no | Operable (usuario) |
| H10 | Sesiones en memoria: un reinicio las pierde y dos réplicas las rompen. La guarda de `WEB_CONCURRENCY` no cubre las réplicas de un PaaS | Sobrevive |

## 8. Decisiones de la sesión

- **Alcance:** desplegable y operable. Sin despliegue en cloud en S15. La sesión de despliegue va en
  M6 tras S16.
- **Uso local solo desde el portátil:** la API y el front se publican en `127.0.0.1`.
- **Briefs, una variable cada uno y en este orden:**

| # | Brief | Huecos | Coste real |
|---|---|---|---|
| 1 | Producción en Compose: puertos, forma de producción, inicialización de la base desde artefactos, `uv` fijado, rol de mínimo privilegio, `/health/live` y `/health/ready`, comprobación de la frontera | H1–H5 | ≈ 0 |
| 2 | CI mínimo en GitHub Actions, sin secretos reales | H7 | 0 |
| 3 | Operabilidad: runbook, smoke test con una pregunta fuera del catálogo y mensajes distintos por código de error en el front | H6 | 1 consulta |
| 4 | Deadline de extremo a extremo que acota las capas de reintento, con el timeout del cliente derivado | H8 | Pocas consultas |
| 5 | «How to read an answer» en el front, más `description` en los campos del contrato | H9 | 0 |

- **Aplazado a S16:** monitorización de calidad, la puerta de evaluación en CI, moderación de los
  comentarios del feedback, alertas de coste y el juez de soporte por cita.
- **Aplazado con disparador:** sesiones persistentes (H10). Se retoman al desplegar con más de una
  réplica o si se observan reinicios a mitad de uso. Hasta entonces, el runbook lo documenta como
  comportamiento esperado.
