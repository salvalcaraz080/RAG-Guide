# UX — UAT del brief 4: dirección visual «mission control»

Toda la UAT se hizo contra el **backend de fixtures**, sin coste de LLM: el brief no tiene pasada en
vivo. Las capturas se tomaron con Playwright en claro y oscuro, a 1440 y 390 px:

- `scripts/ux_captures.py --brief 4`: las escenas propias de la dirección (`data/groundtruth/uat/screens/ux/brief-4/final/`);
- `--brief 3` y `--brief 2`: **regresión** de las escenas de lectura y de la puerta
  (`data/groundtruth/uat/screens/ux/brief-4/regress-3/` y `regress-2/`).

Se conserva una selección de capturas por carpeta y todos los JSON de axe y métricas; el resto
se podó.

El contraste se mide con axe-core en cada escena (`axe.json`). Payloads en
`data/groundtruth/generation/runs/uat_ux_4_20261106.json`. Hay un registro por caso, con
`verdict = pending` (`records check`: 58 válidos). **Juzga el chat.**

Las escenas del brief 1 no se repiten aparte: las cubren las del brief 3, más la espera y el error
de la escena 4. Sus premisas de sidebar y de «Technical limits» ya no existen.

## Casos

| Caso | Escenas | Premisa | Qué comprobó CC |
|---|---|---|---|
| `UX-4-direction` | todas | Dirección A en toda la app: paleta de consola, títulos en mono, acentos del panel, avatares propios, claro y oscuro | Captado en las cuatro combinaciones. Ámbar `#F2A93B` en oscuro y `#8A5300` en claro |
| `UX-4-header` | `final/empty_*`, `final/compact_*` | Banda baja con nombre, qué es ECSS, independencia y un satélite sobre Europa; una línea con conversación y en las otras páginas | Banda de ~135 px a 1440. Compacta en la misma ejecución de la primera pregunta. La ilustración se oculta a 390 px |
| `UX-4-topics` | `final/empty_*`, `final/topic_hover_*` | Tarjetas de tema con icono; un clic lanza la pregunta | Cuatro tarjetas. El hover enciende la barra de acento. El clic deja la pregunta y la respuesta en el chat |
| `UX-4-dev-only` | `regress-3/card_*`, `regress-3/partial_*` | Producción no muestra cómo se añadió un pasaje ni lo no citado; dev sí | Sin ➕ ni «In context, not cited» en producción. Tests en los 11 fixtures |
| `UX-4-about` | `final/about_*` | «About» explica qué es, cómo responde, qué no es, la independencia y RAG | Página `/about` con cuatro secciones; «What is RAG?» es la última. El menú ⋮ remite a ella |
| `UX-4-wait-error` | `final/waiting_*`, `final/error_*` | Espera con esqueleto y error en el estilo de la dirección | Esqueleto con la rejilla de la respuesta. El error 502 se explica en el idioma del usuario |
| `UX-4-labels` | `regress-3/partial_*` | «Complete answer» y «Partial answer»; los huecos de una respuesta nueva empiezan con «What I could not find…» | Las insignias, en las capturas. El encabezado nuevo **no sale en las capturas**: los fixtures son respuestas reales anteriores. Lo cubren el test de composición y el `api` reconstruido (`NOT_FOUND_HEADER` comprobado dentro del contenedor) |
| `UX-4-contrast` | `final/axe.json`, `regress-3/axe.json` | axe-core no encuentra violaciones en ninguna escena medida | **0 violaciones** en las 16 escenas de `final` y en las 24 medidas de `regress-3`. La tabla a 390 px sigue sin poder medirse (fallo interno de axe, como en el brief 3) |
| `UX-4-gate` | `regress-2/metrics.json` | Clic → cláusula en < 300 ms, sin rerun ni salto de scroll, también en turnos anteriores; sin movimiento con reduced motion | **3–36 ms** en las cuatro combinaciones, 0 frames enviados, scroll idéntico, también en turnos anteriores. Las animaciones están bajo `prefers-reduced-motion` |

## Fallos encontrados en la propia UAT, ya corregidos

1. **A 390 px la hoja inferior no se veía.** La métrica `visible` de la puerta dio `False`. Causa:
   la animación de aparición con `fill-mode: both` dejaba el bloque como marco de la hoja fija.
   Tras el arreglo: 6 de 6 clics visibles, 3–33 ms.
2. **El panel pegado quedaba en y=44, bajo la barra.** Causa: el padding nuevo no entraba en el
   `max-height`. Tras el arreglo: de y=64 a y=848.

## Qué mirar al juzgar

1. **Europa** es un contorno estilizado y pequeño: se reconoce como Europa, pero no es un mapa.
2. **Las tarjetas de tema** son provisionales: el brief 5 cambia los temas y decide su control.
3. **La página «About»:** que el texto diga lo justo, sin prometer más de lo que el sistema hace.
4. **El ámbar en modo claro** (`#8A5300`) es más marrón que ámbar: es el precio del contraste AA.

## Veredicto

**Pasa (chat, 2026-11-06).** Casos `UX-4-*` → `ok`. La dirección A con el feedback de Salva funciona:
cabecera baja, título que dice qué es, independencia explícita, Europa sin emblemas. Al brief 7:
a 390 px la navegación se sale por la derecha («About» queda cortado); el sombreado de las citas
pesa cuando casi todas las viñetas son citas (bajar intensidad).
