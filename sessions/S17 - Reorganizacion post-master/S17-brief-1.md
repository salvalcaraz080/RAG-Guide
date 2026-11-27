# S17 · Brief 1 — Reorganización: docs, higiene y clave

**Insumos:** `RAG-Guide/sessions/Auditoria post-master/audit-report.md` (la evidencia) y
`audit-triage.md` (las disposiciones). Cada tarea cita los IDs; la evidencia no se repite aquí.

**Rama:** `s17-reorganizacion` desde `main`. **Un commit** al final. Crear issues, milestones y el
Project en GitHub está autorizado por Salva.
**Coste LLM:** cero. Sin pasada real.
**Guardas preregistradas:**
- La suite sigue en verde y con el mismo número de tests, salvo los que se muevan con los scripts.
- `ruff` limpio.
- `accepted.py gate` → `OPEN`, salvo en la Tarea 5 (ver allí).
- Ningún cambio de comportamiento en `app/` ni en `frontend/`: solo comentarios, docs y config de
  ejemplo, más la Tarea 5.

Si una guarda falla, parar y reportar.

---

## Tarea 0 — GitHub Issues como única lista de trabajo y deuda (antes que el resto)

Decisión de Salva: el seguimiento pasa a GitHub Issues de `salvalcaraz080/RAG-ECSS`.
- **Milestones:** `F0 Reorganización`, `F1 Corpus completo`, `F2 Valor para ECSS`,
  `F3 Presentación` y `F4 Tras la respuesta`, con la descripción tomada de `RAG-Guide/ROADMAP.md`.
- **Etiquetas:** `watch` (deuda conocida sin trabajo asignado), `bug`, `debt`, `docs`, `eval`, `ops`,
  `security` y `salva` (acción humana: cuentas, facturación, aceptaciones).
- **Issues:** una por cada fila de `audit-triage.md` y por cada tarea del roadmap.
  - El título es claro. El cuerpo lleva el ID de la auditoría (p. ej. `E3-01`), la evidencia resumida
    en dos líneas con un enlace al informe, y la disposición del triaje.
  - Las filas «Vigilar» van con `watch` y sin milestone. Las filas «Cerrar» no se crean.
  - Las tareas de este brief van al milestone F0, y las cierra el commit (`closes #n`).
- **Project:** «RAG-ECSS» en vista de tablero (Backlog · Ready · In progress · Review · Done), con
  todas las issues y la automatización por defecto (issue cerrada → Done).
- Si `gh` no tiene el scope `project`, crear todo lo demás y dejar en el resumen el comando para Salva
  (`gh auth refresh -s project`). No es motivo para parar.
- Reportar el mapa ID → número de issue en `S17-decisions-1.md`.

## Tarea 1 — Reestructurar la documentación (2c, opción A)

**`ARCHITECTURE.md` §0 «Estado y cifras vivas»** (nuevo, al principio): el estado del sistema en
pocas líneas y **una tabla única** con todas las cifras que hoy se copian en 3–5 sitios: huella del
corpus, chunks en el fichero y en la base, conteos del golden set y de abstención, `output_key`
aceptada, tope de coste, modelos, timeouts, número de tests y lo que figure en la tabla de
duplicación del informe. Cada cifra con su fuente: el fichero o el comando que la reproduce.

**Regla nueva, que se escribe en `CLAUDE.md`:** una cifra viva se escribe solo en §0; el resto de
los docs la referencia. `CHANGELOG.md` es historia y queda fuera de la regla.

**`.claude/CLAUDE.md` → unas 200 líneas.** Se queda con: qué es el proyecto (sin «máster»), mapa
«Dónde vive cada cosa», stack, convenciones, tests, dependencias, variables de entorno, dominio,
lista de deuda y **«Cómo se trabaja»** reescrito.
- Sale: el «Estado actual» completo, que pasa a §0 si es estado o desaparece si es narrativa de
  sesión (`:279-312`), y la nota de numeración de módulos.
- «Cómo se trabaja» describe el flujo vigente: Claude Chat decide y escribe briefs en
  `RAG-Guide/sessions/SNN - <objetivo>/`; CC ejecuta de principio a fin. Las reglas de alcance,
  llamadas reales, identidad de salida, UAT, commits y paradas se mantienen; se quita todo lo que
  depende del máster.
  - Puntos de parada: segunda pasada real, aceptación humana, merge a `main`, decisiones de
    producto, operaciones irreversibles y cuentas.
  - Arranque: CC busca el brief más reciente en `RAG-Guide/sessions/`. El roadmap vive en
    `RAG-Guide/ROADMAP.md`; CC no lo edita.
- El checklist de fin de sesión se reescribe con las mismas reglas.

**`ARCHITECTURE.md` §2 «Evolución por módulos»**: se sustituye por un párrafo que remite al
`CHANGELOG` para la historia y a `RAG-Guide/ROADMAP.md` para lo que viene. Fuera de §0 y §2,
`ARCHITECTURE.md` no se reestructura (la opción C queda aplazada); solo se corrigen los desvíos de la
Tarea 2.

**`README.md`**: se reescribe al contrato vigente (E2-05): el estado sin «M2», un ejemplo de
respuesta con el `QueryResponse` real y un Setup con todas las variables obligatorias.

`COMMANDS.md` no está en git; es de Salva. No se toca, y se le avisa en el resumen de lo que ha
quedado obsoleto (E2-06).

## Tarea 2 — Reconciliar los desvíos

- **E2-01:** comentario de `app/config.py:120`.
- **E2-02 / E1-X4:** estado de ramas.
- **E2-03:** golden set (1.203 / 683).
- **E2-04 / E1-X1:** `delegated` indexado.
- **E2-07:** `ingestion` en el orden de `corpus/`.
- **E2-08:** la cifra de 204 chunks por encima de la ventana. Dar las dos cifras con su contador.
- **E2-09:** las 9 variables que faltan en §6.
- **E1-X5:** la cifra vigente de `names_standard_xref`, con su medición.
- **Lista de deuda:** pasa a las issues (Tarea 0). `CLAUDE.md` § Decisiones pendientes y
  `ARCHITECTURE.md` §7 quedan como un párrafo que remite a las issues (`label:watch` y milestones),
  más, si acaso, una lista corta de **límites que afectan al escribir código** (p. ej. una instancia y
  las sesiones en memoria), cada uno con su número de issue. Lo marcado «Cerrar» en el triaje
  desaparece. a08, la precisión multiturno (q10, q14) y q26 (E1-X3) entran como issues.
- **E2-10:** quitar las citas a M1/M2/M6 y a «brief» de los comentarios de código y de tests (7
  sitios). Que el comentario diga la condición, no la sesión.
- **2b:** cada ubicación de la lista se reescribe o desaparece con las Tareas 1 y 2.
  `corpus/RUNBOOK.md` incluido. El campo `session` de `records.jsonl` y los ids de UAT **no se
  tocan**: son identidad de datos.

## Tarea 3 — Higiene del repo

- **E5-02:** `git mv` de los scripts de sesión y de los `output_*.txt` a `scripts/archive/`, con un
  `README` de una línea («no se mantienen»). Si un test o un CLI importa alguno, se queda donde está
  y se reporta.
- **E5-03:** `playwright` al grupo `dev` de `pyproject.toml` y `uv lock`.
- **E3-07 y `.env.example`:** cambiar los valores de ejemplo a placeholders que no funcionen tal cual
  (`change_me_*`, también en `POSTGRES_PASSWORD`). `LOG_LEVEL` del ejemplo a `INFO`.
- **E5-07:** no borrar ramas. Listar en el resumen las ramas mergeadas que se pueden borrar; lo decide
  Salva.

## Tarea 4 — Base de desarrollo al día (E3-13)

`init` (o `alembic upgrade head`) sobre la base de dev, hasta `0008`. Verificar que existen
`request_log` y la vista de coste, y que una `/query` de humo ya no deja `request_log_write_failed`.
El humo puede salir del catálogo si así no se gastan llamadas; si exige una llamada real, se hace solo
una y se declara su coste.

## Tarea 5 — `LLM_FALLBACK_MODEL` en la identidad de salida (E4-14)

Añadirlo a `_KEY_SETTINGS`. Es el modelo que responde cuando falla el primario, y hoy su cambio no
mueve la clave.
- Si la `output_key` cambia (es lo esperado), la guarda del gate **cambia a propósito**: reportar la
  clave nueva y la identidad completa, y dejar el gate en `CLOSED`. **No escribir `accepted.json`.**
  Salva la acepta tras el veredicto del chat, y la salida servida no cambia.
- El catálogo también queda invalidado por la clave: reportar cuántas entradas y si basta
  `catalog recompose`, sin ejecutarlo.

---

## Entregables

- Commit en `s17-reorganizacion`.
- `S17-decisions-1.md` en la carpeta de la sesión: el mapa de IDs de auditoría a issues, qué se
  movió, qué cifras entran en §0 y las líneas finales de `CLAUDE.md`.
- `S17-uat-1.md`:
  - `wc -l` antes y después de cada doc.
  - `grep` de «máster|M[1-6]\b|brief» en docs y código: antes y después.
  - Salida de la suite, del gate y de la Tarea 4.
