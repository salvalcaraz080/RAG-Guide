# UX — Brief 4: dirección visual (más fresca, con imagen)

> Rama `ux-frontend`, tras el brief 3. Solo `frontend/`. Sin coste de LLM (fixtures). **Tiene una
> parada:** la dirección visual es decisión de Salva.

---

## 0. Problema

La página es correcta pero plana: texto sobre fondo liso, sin imagen ni identidad, avatares por
defecto. Para la carta de presentación ante el sector (PLD Space) tiene que parecer un producto.

## 1. Restricciones (no negociables)

- **Cero CSS contra selectores internos de Streamlit.** Lo visual que Streamlit no dé con
  `config.toml` se hace en **componentes CCv2 propios** (cabecera/hero, tarjetas de tema,
  avatar…). Si una dirección solo se puede hacer con CSS interno, se descarta o se reporta: **eso
  cuenta para la puerta de salida a front a medida**.
- **Imágenes sin problema de licencia ni de marca:** ilustración **original** (SVG propio: trazado
  orbital, *blueprint*, retícula técnica, siluetas genéricas de lanzador o satélite) o, si es
  fotografía, solo de **dominio público** (p. ej. NASA, con su atribución). **Ningún logo de ECSS,
  ESA ni de agencias**, ni nada que sugiera que el producto es oficial o está avalado.
- Contraste AA del brief 3 se mantiene (axe-core, 0 violaciones). Claro y oscuro.
  `prefers-reduced-motion` respetado.
- Usar la skill de diseño de front-end que tenga CC disponible como guía.

## 2. Fase A — tres direcciones (y parar)

Tres direcciones **distintas de verdad**, cada una aplicada a tres pantallas (estado vacío, respuesta
con panel de fuentes, página «Indexed standards»), en claro y oscuro a 1440 px. Ideas de partida, no
obligatorias:

1. **Mission control:** oscuro por defecto, retícula fina, acentos de un color vivo, datos en mono.
2. **Blueprint técnico:** papel claro, líneas de plano, ilustración de trazado orbital en la
   cabecera, tipografía de ingeniería.
3. **Editorial sobrio:** mucho blanco, una imagen protagonista en el hero, jerarquía tipográfica
   fuerte, tarjetas con sombra suave.

Cada una con: paleta (con ratios de contraste), tipografía, el hero con su imagen, avatares propios,
tarjetas de tema del estado vacío (con icono), y **dos micro-interacciones** (p. ej. aparición del
bloque de respuesta, pulso del chip seleccionado, hover de tarjetas). Prototipos con el backend de
fixtures; código de las direcciones descartadas fuera del commit final.

**Parada:** capturas en `captures/brief-4/directions/` y una tabla breve en `UX-decisions-4.md`.
CC para. **Salva elige** (o mezcla); el chat lo pasa a CC.

## 3. Fase B — implementar la elegida

Aplicarla a toda la app: cabecera/hero, estado vacío (dejando sitio para los temas del catálogo del
brief 5), avatares, bloque de respuesta y panel, página «Indexed standards», páginas de error y
espera. El esqueleto de espera adopta el estilo.

## 4. UAT y cierre

Capturas claro/oscuro 1440/390 de todas las escenas de los briefs 1–3 con la nueva dirección, axe-core
sin violaciones, tiempos de interacción del brief 2 sin empeorar (clic → tarjeta < 300 ms).
`UX-decisions-4.md`, `UX-uat-4.md`, docs, CHANGELOG, **un commit**.
