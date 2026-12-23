# Issues nuevas — feedback de Salva (2026-12-23)

Las abre CC con `gh issue create`, una por bloque: título, cuerpo, etiquetas y milestone tal cual.

---

## 1 · «Indexed standards» deja de girar en torno al software

**Milestone:** F2. **Etiquetas:** `ux`.

La página «Indexed standards» sigue organizada para un corpus de 26 documentos centrado en software. Con
202 documentos de todas las ramas, la columna «Software relevance» sobra y orienta mal al lector.

**Qué se pide:**
- Quitar «Software relevance».
- Revisar el tier (CORE / RELATED / ADJACENT): también es una clasificación relativa al software. En la
  tabla, sustituirlo por algo neutro. Dentro del sistema (evaluación, puerta de cobertura) se mantiene
  hasta que se redefina.
- Añadir la metadata útil que ya tenemos, sin scrapear nada nuevo:
  - rama (E/Q/M/U) y código de dominio (`branch`, `domain_code` del inventario);
  - tipo (estándar / handbook);
  - revisión y fecha de publicación;
  - enlace a la página en ecss.nl (`source_url`);
  - un indicador de cobertura: cláusulas citables y cláusulas con página.
- Buscador y filtros por rama y tipo.

**Criterio de cierre:** la tabla no nombra el software como eje y cada fila enlaza a ecss.nl. UAT de
render a 1440 y 390 px.

---

## 2 · Prefiltrar por área de conocimiento en el chat

**Milestone:** F2. **Etiquetas:** `watch`, `retrieval`.
**Gatillo:** que la calidad fuera de software mejore (#97). Sin eso, el filtro dirige al usuario hacia las
respuestas más débiles.

Un ingeniero que pregunta por un tema de ingeniería concreto puede querer excluir los documentos de
software, management, etc. Propuesta: un selector opcional de área (por rama E/Q/M/U, o por las áreas del
catálogo) que restrinja el retrieval a esos documentos.

**A medir antes de construir:**
- Con el golden set v4, por estrato, ¿cuánto sube la precisión del retrieval con el filtro de área
  correcto? ¿Y cuánto se pierde cuando la respuesta está en otra área? (Las consultas
  `cross_standard` y `graph_*` son las de riesgo.)
- ¿Las expansiones por referencia cruzada (`xref`, `graph_*`) respetan el filtro o lo atraviesan? Una
  cláusula de ingeniería que remite a un estándar Q puede necesitar esa cita.
- `RETRIEVAL_ROUTING = filter` ya filtra por documento nombrado. Ver si el filtro de área cabe en el
  mismo punto, sin un segundo mecanismo.

**Criterio de cierre:** medición con y sin filtro por estrato, decisión documentada (activar, dejarlo
opcional o descartarlo) y, si se activa, UAT del control.
