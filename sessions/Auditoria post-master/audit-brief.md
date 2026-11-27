# Brief — Auditoría post-máster (read-only)

**Tipo:** auditoría **read-only**. Es una excepción al ciclo de sesión: no hay revisión teórica ni
resumen. CC **investiga y reporta hechos**; la disposición de cada hallazgo (arreglar, diferir,
descartar) la decide el chat sobre este informe. *Medir y reparar son tareas distintas*: aquí no se
repara nada.

**Por qué ahora.** S16 fue la última sesión del máster. Hasta aquí, el temario decidía qué tocaba
después. A partir de ahora lo decide el producto, y el informe es el inventario sobre el que el chat
escribirá el **roadmap** y las **instrucciones nuevas** (de este proyecto y `CLAUDE.md`). Un hallazgo
sin evidencia no sirve para eso.

**Árbol auditado:** `RAG-ECSS` en `s16-llmops` @ HEAD (`35158dc` o posterior), sin cambios locales.

**Salida — un único fichero:** `RAG-Guide/sessions/Auditoria post-master/audit-report.md`.

**Coste:** **cero llamadas LLM**. Sin pasadas reales, sin embeddings nuevos. Se puede ejecutar
`uv run pytest`, `accepted.py gate`, `ops_report` y las diagnósticas que ya existen en
`corpus/diagnostics/` y `scripts/`. **No escribir tooling nuevo**: si un hecho solo se puede
establecer con una herramienta que no existe, va como `INDETERMINADA`, diciendo qué haría falta.

## Fuera de alcance

- No editar código, docs, migraciones ni `.env`. El único fichero que CC crea es el informe.
- No commitear: en `RAG-ECSS` no cambia nada. El informe lo commitea Salva junto con `RAG-Guide`.
- No clasificar por disposición («diferible», «para M6», «fase 2»). Solo estado y evidencia.
- No proponer roadmap ni orden de trabajo: eso es del chat.
- No auditar la RAG Guide: la revisa el chat en paralelo.

---

## Vocabulario

**Estado** (solo para la deuda documentada, Eje 1): exactamente uno de
- `VIGENTE`: el repo confirma que sigue existiendo tal como se describe.
- `RESUELTA`: está corregida de facto, pero el doc sigue diciendo que está abierta.
- `NO_APLICA`: nunca fue deuda real, o un cambio posterior la anuló. Decir por qué.
- `INDETERMINADA`: no se puede establecer sin información o una decisión que CC no tiene. Decir qué falta.

**Nivel epistémico** (para todo hallazgo):
- **Tier 1 · Objetivo**: tiene oráculo (test, grep, diff, salida de herramienta).
- **Tier 2 · Juicio**: sin oráculo. CC **propone con trade-offs** y no lo presenta como defecto.

**Severidad:**
- **S1**: puede dar una respuesta o cita incorrecta sin que nada avise, o bloquea un despliegue real.
- **S2**: encarece o hace frágil el siguiente cambio.
- **S3**: higiene.

**Cada hallazgo:** ID (`E<eje>-<n>`), una línea, tier, severidad y evidencia (`archivo:línea`,
comando y su salida, conteo). Sin evidencia no hay hallazgo.

---

## Eje 1 — Deuda documentada: chequeo de realidad

Recorrer **toda** la deuda abierta y reconciliarla: **un item por cada deuda real**, anotando todas
las fuentes donde aparece. Si dos fuentes dan estados distintos para la misma deuda, eso ya es un
hallazgo.

Fuentes:
- `.claude/CLAUDE.md` § Decisiones pendientes.
- `ARCHITECTURE.md` § 7.
- Los `SNN-decisions*.md` de S09–S16 y de `pre-M6*` en `RAG-Guide/sessions/`: todo lo marcado como
  diferido, aplazado, «fuera de alcance» o debilidad conocida.
- Las debilidades conocidas del cierre de S16: a08, precisión multiturno (q10, q14) y q26.

Tabla: **Ref · Deuda (1 línea) · Estado · Evidencia**.

## Eje 2 — Documentación: desvío y aptitud

**2a · Desvío (Tier 1).** Afirmaciones de `CLAUDE.md`, `ARCHITECTURE.md`, `RUNBOOK.md`,
`corpus/RUNBOOK.md`, `COMMANDS.md` y `README.md` que el repo contradice: árboles de ficheros, cifras
(tests, chunks, umbrales), comandos que ya no existen o no corren, valores de config.
Caso conocido para comprobar: el tope diario de coste. El valor vigente es **0,50 USD**, una decisión
de Salva (commit `35158dc`). Antes era 2 USD. Verificar que el código, `.env.example` y todos los docs
dicen 0,50, y listar cada sitio que siga diciendo 2.

**2b · Dependencia del máster (Tier 1).** Listar todos los sitios de los docs, y de los comentarios
de código si los hay, que organizan el trabajo por el máster: numeración de sesiones como «estado»,
«M6», «lo introducirá el máster», «siguiente: SNN», el flujo de sesión de `CLAUDE.md` § Cómo se
gestiona este proyecto. Sin máster, todo eso queda obsoleto. Basta la lista con su ubicación; no
reescribir.

**2c · Aptitud (Tier 2).** Medidas: `ARCHITECTURE.md` tiene 3.220 líneas, `CHANGELOG.md` 4.205,
`corpus/RUNBOOK.md` 1.049, y `CLAUDE.md` 626 (unas 300 de ellas en «Estado actual»). Reportar:
- Qué fracción es **estado actual** y qué fracción es **historia de sesiones**. Basta una estimación
  por sección, con el criterio que se usó.
- Duplicación entre docs: el mismo hecho mantenido en dos o más sitios.
- Qué tiene que leer CC para arrancar una tarea típica, y cuánto ocupa.
- Una propuesta de reestructuración con trade-offs, sin aplicarla.

## Eje 3 — Distancia a producción

Estado actual de cada punto, con evidencia: **qué hay, qué no hay y qué se asume**. Sin recomendar
soluciones. Si un punto no tiene oráculo, va como Tier 2.

- **Acceso:** autenticación y autorización, rate limiting, CORS, límites de tamaño de entrada y
  exposición de endpoints de admin, ops o debug.
- **Secretos:** de dónde salen, qué se loguea (comprobar que ninguna clave ni prompt completo acaba
  en logs o en `request_log` sin intención) y qué hay en git.
- **Datos personales:** qué guardan `request_log`, `feedback` y las sesiones (texto de usuario, IP,
  identificadores), con qué retención, y si hay borrado por usuario. Hechos; la valoración RGPD es
  del chat.
- **Supuestos de instancia única:** sesiones en memoria (D25), tope de coste, caches, locks. Qué se
  rompe con dos réplicas.
- **Persistencia y backup:** qué estado vive solo en la base o en un volumen local, y si hay backup
  o restore documentado y probado.
- **Artefactos de datos:** cómo llega `data/processed/` a un entorno nuevo, si es reproducible y si
  hay fingerprint o versión.
- **Cadena de suministro:** dependencias fijadas (`uv.lock`), imagen base, usuario del contenedor y
  versiones de modelo fijadas. Vulnerabilidades solo con una herramienta ya disponible; si no la
  hay, `INDETERMINADA`.
- **CI:** qué corre y qué no. Las ramas sin push (`s15-llmops`, `s16-llmops`) y lo que depende de
  ellas.
- **Transparencia hacia el usuario** (Art. 50 del Reglamento de IA): qué ve hoy el usuario que le
  indique que habla con una IA, y cómo se marcan las limitaciones. Solo hechos.

## Eje 4 — Inventario de evaluación

- Cada conjunto (golden set de retrieval, abstención v2, multiturno y cualquier otro): tamaño, qué
  mide, cómo se anotó, último resultado con fecha y clave, y si lo vigila una puerta.
- La puerta `accepted.py gate`: qué cubre exactamente y qué cambio podría pasar sin activarla.
- **Lo que no se mide** (Tier 2): dimensiones del producto sin instrumento, como citas entre
  estándares, tablas, latencia de extremo a extremo, consultas fuera del corpus CORE, idioma de la
  pregunta y robustez a reformulación. Indicar si hay datos en `request_log` que permitirían
  medirlas.

## Eje 5 — Salud del repo (solo Tier 1)

- Tests: número, tiempo de la suite y si alguno se salta, está marcado `xfail` o es intermitente.
- Código muerto, scripts de investigación puntual que siguen commiteados, dependencias sin usar,
  restos de debug y `__pycache__` en la raíz o en git.
- Estado de git: ramas, commits sin push y ficheros sin seguimiento relevantes.

---

## Formato del informe

1. **Resumen ejecutivo** (máx. 1 página): los hallazgos S1, cuántos hay por eje y severidad, y las
   tres cosas que más sorprendieron frente a lo que dicen los docs.
2. **Ejes 1–5**, con cada eje ordenado por tier y severidad.
3. **Anexo:** comandos ejecutados y su salida resumida, para que cada hallazgo se pueda reproducir.

Si algo bloquea la auditoría (la suite no corre, la base no levanta), CC no lo arregla: lo reporta
como hallazgo S1 y continúa con lo que pueda.
