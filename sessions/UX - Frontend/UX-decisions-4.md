# UX — Decisiones del brief 4: dirección visual

> **Fase A y fase B hechas.** Salva eligió la **dirección A (mission control)** con feedback (§5); la
> fase B la aplica a toda la app. Fase A: tres direcciones prototipadas contra el backend de
> fixtures, sin coste. Cada una está aplicada al estado vacío, a la respuesta con su panel de fuentes
> y a «Indexed standards», en claro y oscuro a 1440 px.

Capturas en `data/groundtruth/uat/screens/ux/brief-4/directions/` (se conserva la respuesta en oscuro de cada dirección) (pantallas:
`empty`, `empty_hover`, `answer` y `standards`). Contraste en `directions/axe.json`. Los prototipos
se borraron tras la elección: lo descartado no entra en el commit.

## 1. Las tres direcciones

| | **A · Mission control** | **B · Blueprint técnico** | **C · Editorial sobrio** |
|---|---|---|---|
| Idea | Consola de operaciones: panel con retícula fina, datos en mono, un acento ámbar | Hoja de plano: papel azul con retícula, doble marco, cajetín y tipografía condensada de ingeniería | Mucho blanco, una fotografía protagonista, jerarquía serif fuerte y tarjetas con sombra suave |
| Paleta oscuro | fondo `#0B0F14`, texto `#E6EDF3`, acento ámbar `#F2A93B` | fondo azul plano `#0E2747`, texto `#EAF2FC`, acento `#9CC5FF` | fondo `#121417`, texto `#EDEEEF`, acento `#FF8A98` |
| Paleta claro | fondo `#F3F5F7`, texto `#0C1117`, acento `#8A5300` | papel `#F1F6FB`, tinta `#05162C`, acento cobalto `#1B56B0` | blanco, texto `#16181B`, acento carmín `#A3172F` |
| Contraste (claro / oscuro) | texto 17,3 / 16,3 · acento 5,8 / 9,6 · caption 4,8 / 6,3 | texto 16,7 / 13,3 · acento 6,4 / 8,5 · caption 4,7 / 5,7 | texto 17,8 / 15,9 · acento 7,7 / 8,2 · caption 4,7 / 6,3 |
| Tipografía | Plex Sans para el cuerpo; títulos y datos en Plex Mono, en mayúsculas espaciadas | Plex Sans para el cuerpo; títulos en **Plex Sans Condensed** (OFL, autoalojada como la Plex actual); cotas en mono | Plex Sans para el cuerpo; títulos en **Source Serif** (viene con Streamlit) |
| Hero | Panel de consola. **SVG original:** un satélite en órbita heliosíncrona sobre el limbo terrestre, su traza en tierra y etiquetas `ALT 512 km · INC 97.4° · SSO · LTAN 10:30` | Hoja con doble marco. **SVG original:** transferencia de Hohmann entre dos órbitas (r₁, r₂, Δv₁, Δv₂) y un cajetín de plano con el nº de estándares | Partido: el título en serif grande a la izquierda y, a la derecha, **«Earthrise»** (Apollo 8, 1968; NASA / Bill Anders, **dominio público**, atribuido en el pie). Sin logos |
| Avatares | Cuadrados: el asistente es un satélite ámbar; el usuario, una silueta sobre pizarra | Cuadrados de plano: el asistente son órbitas concéntricas en cobalto; el usuario, una silueta a trazo | Círculos: el asistente es un planeta con órbita sobre carmín; el usuario, una silueta sobre gris |
| Tarjetas de tema | Losetas de consola con barra de acento lateral que se enciende; título en mono | Detalles de plano, cuadrados, con marcas de registro en las esquinas | Sin borde, con sombra suave; título en serif |
| Micro-interacción 1 | El bloque de respuesta aparece como una lectura de consola (fundido y subida corta) | La órbita de transferencia del hero **se dibuja sola** al abrir la página | La respuesta sube a su sitio con un fundido |
| Micro-interacción 2 | El chip seleccionado **late una vez** con un anillo ámbar | La tarjeta se levanta del plano con una sombra desplazada al pasar el ratón | La tarjeta sube y su sombra se hace más profunda al pasar el ratón |
| Riesgo | El ámbar sobre negro es el registro «consola», muy visto; en claro pierde carácter | El texto pequeño del dibujo apenas se lee; dos marcos pueden cansar | La foto pesa en el escaparate, y el carmín de las citas en oscuro resulta muy rosa |

Las tres respetan `prefers-reduced-motion`, que apaga todas las animaciones.

## 2. Restricciones comprobadas

- **Cero CSS contra internos de Streamlit en las tres.** Todo lo visual nuevo vive en:
  - `config.toml` (paleta, tipografías, radios);
  - dos componentes CCv2 nuevos (`hero` y `topics`);
  - el CSS del componente de respuesta;
  - avatares como imagen en `st.chat_message(avatar=…)`, que es la API nativa.

  Ninguna dirección ha hecho falta descartarla por eso.
- **Imágenes:**
  - los SVG son originales, hechos aquí;
  - la única fotografía es de dominio público (metadatos de Wikimedia Commons: «Public domain»,
    NASA / Bill Anders) y va atribuida;
  - no hay ningún logo de ECSS, ESA ni agencias, ni nada que sugiera aval.
- **Contraste (axe-core):** 0 violaciones en las 16 pantallas medidas. La respuesta de C queda sin
  medir en claro y en oscuro, por el fallo interno de axe ya conocido en el brief 3. Se medirá en la
  fase B.

## 3. Comunes a cualquier elección (fase B)

- **Hero compacto cuando hay conversación.** En las tres, el hero a tamaño completo empuja la
  respuesta hacia abajo. Con conversación debería reducirse a una barra.
- **El estado vacío deja sitio a los temas del catálogo (brief 5).** Las tarjetas de tema ya son un
  componente. Los temas K6 del brief 5 sustituirán a estos cuatro, que hoy salen de las preguntas de
  ejemplo, y K7 pide `st.segmented_control` + pills: hay que decidir si las tarjetas lo sustituyen.
- **Faltan por adoptar el estilo:** el esqueleto de espera, las páginas de error y la página de
  estándares, más allá del hero.

## 4. Fuera de brief, pedido por Salva y hecho en esta pasada

- **Insignias:** «Answered» → «Complete answer» y «Partial» → «Partial answer» (`presentation.py`).
- **Encabezado de huecos:** «⚠️ I could not find in the indexed ECSS standards:» → «⚠️ **What** I
  could not find in the indexed ECSS standards:». Esta cadena la compone el **backend**
  (`composition.NOT_FOUND_HEADER`), así que es el único cambio fuera de `frontend/` de este brief.
  Afecta a toda respuesta nueva y a su copia. Los fixtures capturados conservan el texto antiguo,
  porque son datos reales, y el front reconoce el bloque por su icono y su tipo, no por el texto.
  El `api` está reconstruido.


## 5. Veredicto de Salva y fase B

**Elegida: A · Mission control**, con este feedback, todo aplicado:

| Feedback | Qué se hizo | Nota |
|---|---|---|
| La cabecera es demasiado alta; la imagen solo decora | La cabecera es ahora una **banda** de unos 135 px, con la ilustración a 280 px a la derecha (se oculta por debajo de 640 px). Con conversación y en las otras páginas queda en **una línea**. El chat la repinta compacta en la misma ejecución en que llega la primera pregunta, porque vive en un `st.empty()` | |
| «RAG» no le dice nada a un ingeniero; poner qué significa ECSS | Título **«AI Assistant for ECSS Standards»** (elegido por Salva entre las propuestas). Debajo: «ECSS · European Cooperation for Space Standardization», y en la línea de estado «Independent tool, not affiliated with ECSS or ESA» | «ECSS AI Assistant» podía leerse como producto oficial, y el brief prohíbe sugerir aval |
| Una referencia a Europa | **La traza del satélite cruza Europa**, dibujada a mano: un contorno estilizado sobre el limbo terrestre | La bandera o el círculo de estrellas no: son emblemas regulados que no pueden sugerir aval, y atribuirían el producto a la UE, que no es ECSS. Alternativa propuesta por CC y elegida por Salva |
| Las etiquetas de procedencia («added by cross-reference»…) solo le interesan al dev | En producción, el view-model no lleva marcas ➕ ni en la tarjeta ni en el pasaje. En dev, sí | Revierte la decisión del brief 3 de mostrarlas. Tests: producción no lleva ninguna en ningún fixture, dev conserva las dos |
| (respuesta a la pregunta de CC) «In context, not cited» también es de debug | En producción, `uncited` va vacío y el plegable no se pinta | |
| El título de la cláusula | **Autorizado por Salva para un brief 7, no ahora.** Plan: guardar `sections[].title` en `chunks.metadata`, re-ingesta por upsert, `section_title` en el contrato y fuera del bloque de fuentes del prompt | Anotado en `CLAUDE.md` y en `ARCHITECTURE.md` §7 |
| «About» más detallado, acabando con qué es RAG | Página **«About»** en la navegación (`/about`), con cuatro partes: qué es el asistente, cómo se hace una respuesta (buscar, escribir, comprobar), qué no es (incluida la independencia) y qué es RAG. El menú ⋮ lleva un resumen que remite a ella | Lo que dice del sistema está contrastado con lo que hace: sigue referencias, marca ≈, avisa Needs review y lista lo no encontrado |

**El resto de la fase B:**

- **Tema y tipografía:** paleta de la dirección A en `config.toml`, con los títulos en IBM Plex Mono.
- **Avatares:** en `assets/`.
- **Estado vacío:** tarjetas de tema, cuatro, una por pregunta de ejemplo. Los temas del brief 5 las
  sustituirán.
- **Bloque de respuesta:**
  - micro-interacción de aparición y latido del chip seleccionado;
  - panel con fondo propio;
  - cabeceras de tarjeta y de sección en mono.
- **Sin cambios propios:** el esqueleto y las páginas de error y de estándares toman el estilo del
  tema sin código adicional.

**Dos fallos encontrados en la UAT y corregidos:**

1. **La hoja inferior dejó de verse a 390 px.** La animación de aparición, con
   `fill-mode: both`, seguía «en efecto» sobre `transform`. Eso convierte el bloque en marco de los
   elementos con `position: fixed`, así que la hoja se pintaba dentro del bloque y no en la ventana.
   Ahora la animación es `backwards`. Lo detectó la métrica de la puerta (`visible: False`).
2. **Pegado, el panel quedaba 12 px bajo la barra.** El padding nuevo no entraba en el
   `max-height`. Ahora es `box-sizing: border-box`, y el panel pegado ocupa de y=64 a y=848.

**Fuera del commit:** los prototipos B y C, borrados tras la elección.
