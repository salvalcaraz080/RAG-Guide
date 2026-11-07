# UX — Decisiones del brief 7: título de cláusula y pulido final

> **Hecho.** Coste: 0,0024 USD (la pasada en vivo). Re-ingesta por upsert sin cambiar la huella ni
> la clave del catálogo. Dos puntos quedan para el chat (§3).

## 0. Cierre del brief 6

| Decisión del chat | Qué se hizo |
|---|---|
| Filas de la UAT en `feedback`: marcarlas `rejected` | **Borradas.** Después de escribir el brief, Salva dio el visto bueno para borrarlas («Puedes borrar esos registros»), y esa instrucción, posterior al brief, es la que se siguió. Antes de borrar se comprobó qué eran: 15 filas, todas del 2026-11-06, `review_status = new` y servidas desde el catálogo (13 `poor`, 1 `could_be_better`, 1 `perfect`). `DELETE 15`; la tabla queda vacía |
| «Perfect» sobre una respuesta del catálogo, fuera de `export` | `scripts/feedback.py`: `candidates()` deja fuera `served_from = "catalog"`; `list` las sigue mostrando. Con test |
| Sin importador de veredictos; comentarios sin moderar | Escrito en ARCHITECTURE («Feedback de lectores») |
| Veredictos de UX-3…UX-6 a `records.jsonl` | UX-3…5 ya estaban. UX-6: 8 casos pasan a `ok`, con juez chat. 84 registros válidos |

## 1. Título de la cláusula

| # | Implementación | Diferencia con el brief |
|---|---|---|
| T1 | `ingestion.section_titles` lee `sections[].title` del JSON parseado por `(doc_id, número)` y lo escribe en `chunks.metadata.section_title`. El upsert ahora también reescribe `metadata`, que antes no actualizaba. Dos re-ingestas: 26 documentos, 13.695 chunks, huella `ab3fce8b5cb1a0d4` sin cambios | Dos reglas añadidas, ver abajo |
| T2 | `EvidenceChunk.section_title`, leído en `_selection`, el único `SELECT` de evidencia, así que llega a `/query` y a `/search`. No entra en `<source>`/`<item>` (con test). La clave del catálogo **no cambió**: `4abad3bb389984b9` antes y después de cada re-ingesta, con 9 entradas válidas | — |
| T3 | Cabecera `[n] ECSS-… · cláusula — título`. El título va en una línea, cortado con «…», y entero en el tooltip propio del componente (también con foco). Solo ocupa el espacio que deja la referencia, que puede partir línea. Sin título, como antes | — |
| T4 | Cobertura en las cláusulas citadas: **58 % en el catálogo** (32 de 55) y **51 % en los fixtures** (28 de 55). Todas las que no tienen título son requisitos de Q-ST-80C | Ver §3 |

**Reglas que añadí a T1:**

- **Un número repetido con títulos distintos** dentro de un documento se queda sin título. Hay 4
  (Q-HB-80-01A 4 y 5, Q-HB-80-02 Part 1A 4, Part 2A 4.1.1): no se puede saber a cuál de las dos
  secciones pertenece un chunk. Afecta a 4 chunks.
- **Un encabezado sin ninguna letra ni cifra no es un título.** Q-ST-80C numera sus requisitos con
  un encabezado de texto «.» (224 secciones). Sin esta regla, la tarjeta habría mostrado
  «6.2.3.4 — .». Con ella, lo tienen 13.397 de 13.695 chunks. Los «<<deleted>>» y los títulos de
  más de 150 caracteres (E-ST-70-31C) son el encabezado real del documento y se quedan como están.

**El catálogo y los fixtures** se guardaron antes de que existiera el campo, así que sus átomos no
lo llevaban y las respuestas del catálogo no habrían mostrado ningún título. `scripts/ux_section_titles.py fill`
añade a cada átomo **solo** `section_title`, leído de la base. El diff no cambia ningún otro valor,
y la clave sigue igual tras reiniciar el `api`. `CatalogEntry` lo dice: la respuesta queda
«intacta salvo los títulos de cláusula de su contexto». Una respuesta generada a partir de ahora ya
trae el campo.

## 2. Pulido

| # | Implementación | Diferencia con el brief |
|---|---|---|
| P1 | `render_questions`: un `st.button` por pregunta, con el texto entero partido en líneas, en el estado vacío (tema elegido o destacados) y en «Examples». `ask_example` recibe la pregunta en vez de la clave del widget. El TODO se ha quitado | — |
| P2 | El `st.segmented_control` de navegación va dentro de un `st.container(horizontal_alignment="right")`. Es nativo y sin CSS. A 1440 px queda igual que antes; a 390 px parte en filas y no se sale («About» acaba en x = 272 de 390, y el ancho de página es 390) | **Tres filas**, no dos: ver §3 |
| P3 | La banda de la cita literal baja del 11 % al 7 % del acento (en oscuro, ámbar sobre casi negro). axe-core: 0 violaciones | — |

**Cómo se eligió P2.** Comparé seis variantes en una app aparte:

- `st.pills` y el control a ancho completo siguen saliéndose;
- el control en su propio contenedor parte en filas;
- en **dos** filas solo cabe si «New conversation» pasa a ser solo icono, y eso cambia también el
  escritorio.

## 3. Para el chat

- **Requisitos de Q-ST-80C sin título.** Son la mayoría de lo que más se cita: q23 y q02 no tienen
  título en ninguna de sus tarjetas. Una opción es mostrar el título de la cláusula madre, marcado
  como tal (p. ej. «6.2.3 — Handling of critical software» sobre 6.2.3.4). Es una inferencia y
  cambia lo que dice la tarjeta, así que no se ha hecho.
- **Navegación a 390 px en tres filas.** Para que fueran dos, «New conversation» tendría que ser
  solo icono (con su texto en el `help`) también en escritorio.
- **A 390 px el título se corta mucho** (p. ej. «5.8.2.2 — Sele…»). Se lee entero en el tooltip,
  tocando la tarjeta.
