# UX — Frontend · Consolidado

> Sesión propia del proyecto (no pertenece al máster). Siete briefs y tres tandas de feedback de
> Salva fuera de brief (`UX-decisions-extra*.md`). Rama `ux-frontend`, pendiente de merge a `main`.
> Coste real total ≈ 0,15 USD. Suite: 1.884 en verde.
>
> **Resultado:** el front sigue en **Streamlit**, con Custom Components v2 para la respuesta, y la
> puerta de salida a un front a medida no se ha disparado. El producto pasa de demo a escaparate:
> dirección visual «mission control», citas interactivas con su verbatim al lado, **catálogo de
> ejemplos = golden set con respuesta aprobada**, y **feedback** del lector que alimenta el golden
> set.

---

## 1. Qué se construyó, brief a brief

| Brief | Qué | Resultado |
|---|---|---|
| 1 | Carcasa nativa: Streamlit 1.67, tema claro/oscuro con Plex autoalojada, estado vacío con ejemplos, espera con tiempo transcurrido, insignias de estado | Hecho sin CSS interno. Encontrada y corregida una fuga: la imagen del front instalaba el backend |
| 2 | Bloque de respuesta CCv2: `[n]` como chips, panel de fuentes lado a lado, verbatim formateado con invariante de palabras, copiar con referencias | **Puerta de salida: pasa** (clic → tarjeta en 3–36 ms, sin rerun ni salto de scroll, también en turnos anteriores) |
| extra | Página «Indexed standards» y `GET /api/v1/standards` | Pedida por Salva |
| 3 | Lectura: una línea de estado, citas literales con estilo propio, modales ECSS (`shall`/`should`/`may`/`can`) en negrita dentro de citas y verbatim, `partial` accionable, contraste AA medido (axe-core), sin sidebar en producción | Título de cláusula y selector de tema, parados |
| 4 | Dirección visual: tres prototipos, Salva elige **A · mission control**; cabecera «AI Assistant for ECSS Standards», independencia explícita, ilustración SVG original, página «About» | Procedencia (➕) y «In context, not cited» pasan a solo dev |
| 5 | Catálogo de ejemplos con respuesta precalculada y aprobada | **9 de 26** aprobadas (revisión independiente y juicio del chat); 6 temas |
| 6 | Feedback Poor / Could be better / Perfect, tabla `feedback`, `response_id`, export de candidatas | Hecho; datos de UAT borrados con el visto bueno de Salva |
| 7 | `section_title` en ingesta y contrato (fuera del prompt), ejemplos como botones, navegación a 390 px | Re-ingesta por upsert; clave del catálogo intacta |
| extra 2 | Fuera la página «Examples»; en producción una respuesta de catálogo **no se distingue** de una en vivo | Decisión de producto de Salva (§4) |

## 2. Lo que cambió respecto al resumen

| Resumen | Implementación |
|---|---|
| Streamlit nativo + un componente CCv2 | Cuatro componentes CCv2 (respuesta, hero, temas, esqueleto); la regla «cero CSS interno» se cumplió en toda la sesión |
| Feedback fuera de alcance (sin destino) | Dentro: su destino es el golden set |
| Catálogo como caché para no gastar | **El ahorro es irrelevante** (~0,003 USD por consulta). Lo que vale es el escaparate revisado y que el catálogo **es** el golden set con su respuesta de referencia |
| Respuesta del catálogo marcada «Precomputed» y con una espera propia | En producción no se distingue (§4). El contrato sigue diciendo `served_from` |
| Página «Examples» con buscador | Retirada: los ejemplos solo en el estado vacío |

## 3. Aprendizajes

**De RAG (candidatos a la Guide):**

1. **La reutilización de respuestas que sobrevive en un corpus normativo es un catálogo curado, no
   una caché.** Coincidencia exacta, solo primer turno (y el turno se escribe en el historial),
   respuesta aprobada por un humano, clave de validez sobre todo lo que cambia la respuesta (huella
   del corpus, prompt, modelo, config de retrieval y generación), sin TTL, y apagado en modo
   evaluación. Materializa el «argumento para almacenar respuestas» que dejó la retirada de la caché
   exacta. El disparador es la **latencia y la calidad del escaparate**, no el coste.
2. **Sin TTL, el modelo configurado sí entra en la clave.** La Guide decía que el modelo configurado
   no era un buen slot porque el TTL hacía de red. En respuestas almacenadas sin caducidad no hay
   red: todo lo que cambia la respuesta entra en la clave.
3. **Lo que solo se muestra no entra en el prompt.** `section_title` viaja en la evidencia y no en el
   bloque de fuentes. Así añadirlo no invalidó la clave, que se comprobó estable tras dos re-ingestas.
4. **Catálogo = golden set con respuesta de referencia.** Revisar respuestas como «aptas para
   enseñar» es una medida de generación más exigente que las métricas deterministas: 26 primeros
   turnos pasaron la puerta automática (estado, literalidad, degradaciones) y solo 9 sobrevivieron a
   la revisión. Los patrones de fallo son el diagnóstico (§5).
5. **El feedback del lector es una fuente de candidatas al golden set, nunca una vía de entrada
   automática.** Se guarda en el servidor **lo que se sirvió** (payload serializado por el contrato),
   no lo que envía el cliente. «Perfect» = candidata; la entrada la decide la revisión.
6. **La cita como control.** En un RAG con trazabilidad, el `[n]` resuelve en el cliente al verbatim
   junto a la respuesta, sin ida y vuelta. Formatear el verbatim para leerlo (párrafos, listas,
   tablas) exige un **invariante de palabras** probado: se formatea, nunca se reescribe. Los modales
   normativos se marcan solo dentro de citas verificadas, nunca en lo que redacta el modelo.

**De front-end (genéricos, no van a la Guide):** contraste AA medido con axe-core (y su modo de
fallo silencioso), progreso sin fases inventadas, componentes propios dentro del framework antes
que migrar, puerta de salida preregistrada, imágenes sin marcas ajenas.

## 4. Decisiones de producto de Salva

- Dirección visual A; título «AI Assistant for ECSS Standards»; «Independent tool, not affiliated
  with ECSS or ESA».
- Procedencia de la evidencia y «In context, not cited» solo en dev.
- Catálogo = golden set; solo pregunta exacta; suelo de 5 s en la UI.
- **En producción, una respuesta de catálogo no se distingue de una en vivo**, con la etiqueta
  «Searching the standards and writing the answer…». **Observación del chat, abierta:** esa
  etiqueta afirma un trabajo que no se hace. Propuesta mínima que conserva la consistencia: una
  etiqueta neutra para las dos («Preparing your answer…»). **Cerrado (2026-11-14): Salva decide
  dejarlo como está; el matiz es menor.** El contrato sigue declarando `served_from`.

## 5. Abierto y deuda

- **Calidad del primer turno** (de la revisión del catálogo, en `ARCHITECTURE.md` §7): respuestas de
  plantilla DRD que omiten puntos del verbatim citado; fallos de retrieval servidos como huecos del
  corpus; `delegated` a estándares indexados; huecos que contradice la propia respuesta; citas
  colgantes y repetidas. **Pide una sesión de calidad de generación y retrieval**; tasa de
  aprobación del catálogo (9/26) como medida.
- Título de la cláusula madre para los requisitos de Q-ST-80C sin título (decidido, sin implementar).
- Selector de tema solo en el menú ⋮ (Streamlit 1.67 no tiene API): primera limitación anotada para
  la puerta de salida.
- ~4 s del primer bloque tras arrancar el proceso (una vez por despliegue).
- Feedback: respuestas recientes en memoria de sesión; comentarios sin moderar. Revisar si el
  producto se expone (M6).
- Importador de veredictos de feedback: con el primer lote real.
