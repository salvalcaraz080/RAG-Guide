# UX — UAT del brief 7: título de cláusula y pulido final

**Por API**, contra el stack levantado tras la re-ingesta y con el `api` reconstruido y reiniciado:
`scripts/ux_uat_7.py run`.

- Una respuesta del catálogo (q04), sin coste.
- La pasada en vivo: «What does ECSS-E-ST-40C require for software unit testing?». Costó
  **0,0024 USD**, con un tope de 0,05. Antes de pagarla, `/search` devolvió títulos para la misma
  consulta.

**Por línea de comandos:**

- `scripts.catalog check`, antes y después de cada re-ingesta;
- `scripts/ux_section_titles.py coverage`.

**En el navegador**, con capturas de Playwright: `scripts/ux_captures.py --brief 7 --live`, en
claro y oscuro, a 1440 y 390 px, sobre respuestas del catálogo. La selección está en
`data/groundtruth/uat/screens/ux/brief-7/`, los pasos en `metrics.json` y el contraste en `axe.json`.

Los resultados están en `data/groundtruth/generation/runs/uat_ux_7_20261106.json`. Hay un registro
por caso con `verdict = pending` (`records check`: 84 válidos). **Juzga el chat.**

## Casos

| Caso | Premisa | Qué comprobó CC |
|---|---|---|
| `UX-7-ingest` | La re-ingesta es un upsert que guarda el título en `chunks.metadata`, con los mismos documentos, chunks y huella | `ingestion_complete`: 26 / 13.695, huella `ab3fce8b5cb1a0d4`, `with_section_title` 13.397, `ambiguous_clause_numbers` 4. En la base: 13.397 filas con la clave y 0 con «.» |
| `UX-7-catalog-key` | La clave del catálogo no cambia | `4abad3bb389984b9` antes, tras las dos re-ingestas y tras el relleno de títulos; 0 entradas inválidas. `/examples`: `stale` 0, 8 ofrecidas válidas |
| `UX-7-prompt` | `section_title` viaja en `retrieved_context` y nunca en las fuentes del prompt | Test de contrato: el bloque de fuentes es idéntico con y sin títulos. Que la clave (con el digest del prompt) no cambie lo confirma. En vivo, ningún título aparece en `/prompt` |
| `UX-7-live` | Una respuesta en vivo lleva el título de sus átomos | 30 de 30 átomos con título; las 4 cláusulas citadas también (p. ej. 5.5.3.2 «Software unit testing») |
| `UX-7-card` | Cabecera `[n] estándar · cláusula — título`, una línea, el título entero al pasar el ratón; sin título, como antes | q04: `card_title_light_1440` («[14] … 5.8.2.2 — Selection of the or…»), `card_title_tip_dark_1440` (el título entero), `card_untitled_dark_1440` («[2] … 6.2.6.13», sin título) y `card_title_light_390` (hoja inferior) |
| `UX-7-coverage` | Cuántas cláusulas citadas tienen título y cuáles no | Catálogo: 32 de 55 (58 %). Fixtures: 28 de 55 (51 %). Las que no lo tienen son todas requisitos de Q-ST-80C, con encabezado «.» |
| `UX-7-examples` | Un botón por pregunta con el texto entero, en el estado vacío y en «Examples» | `empty_light_390`, `topic_dark_390`, `examples_light_390`, `examples_dark_1440`. Ninguno con «…»; 8 botones en «Examples» |
| `UX-7-nav` | A 390 px la navegación no se sale | `nav_light_390`: tres filas, «About» de x = 182 a 272 en un viewport de 390, ancho de página 390. `nav_dark_1440`: igual que antes |
| `UX-7-quotes` | Citas más suaves, sobre todo en oscuro, con AA | Fondo al 7 % del acento (`many_citations_dark_1440`, `many_citations_light_1440`, 13 chips) |

## Contraste

axe-core da **0 violaciones** en `empty`, `examples`, `many_citations` y `card`, en las cuatro
combinaciones.

## Lo que se corrigió durante la UAT

1. **El título «.».** En la primera re-ingesta, las cláusulas de requisito de Q-ST-80C se
   guardaron con el título «.» (su encabezado real). Ahora un encabezado sin letra ni cifra no
   cuenta como título, y se re-ingestó.
2. **El catálogo sin títulos.** Las respuestas guardadas no llevaban el campo y el `api` había
   cargado el catálogo antes del relleno. Se rellenó y se reinició el `api` (el catálogo está
   montado).

## Verificación sin coste

- Suite: **1884 verde**.
- Ruff: solo los dos E402 deliberados de `app/main.py`.
- Contenedores `api` y `frontend` reconstruidos con el código del brief.

## Veredicto

**Pasa (chat, 2026-11-07).** Casos `UX-7-*` → `ok`. La clave del catálogo intacta tras dos
re-ingestas confirma que el título es solo de presentación. Puntos del §3:
- **Requisitos de Q-ST-80C sin título:** se adopta mostrar el título de la cláusula madre, marcado
  como tal («in 6.2.3 — Handling of critical software»). No es inferencia: es la jerarquía del
  documento. Queda como deuda para el próximo toque del front.
- **Navegación en tres filas a 390 px:** se acepta.
- **Título muy cortado** (también a 1440 px, «Selection of the or…»): se acepta por ahora. Si
  molesta, el título pasa a su propia línea bajo la referencia.
- Borrado de las 15 filas de la UAT de feedback: hecho con el visto bueno de Salva. Correcto.
