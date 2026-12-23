# S20 · Brief 2c — G0 reformulada y paso B

**Rama:** `s20-versiones-fuente`, sobre `6bc80be`. Un commit, con push. **Issues:** `closes #16`.
**Coste:** 0 USD, como el 2b. **Sin generación.** El paso B (~50 min) va en segundo plano.

## Veredicto del 2b hasta la parada

- Decisión 1 (un texto, un vector) y decisión 2 (comprobación previa): **ok**.
- **G0 se da por cumplida con la reformulación de abajo.** La guarda estaba mal escrita: comparaba dos
  corridas sueltas de un retrieval que no es determinista, porque el proveedor calcula el embedding de
  la consulta en cada llamada. Es el mismo error que el compromiso de S19 sobre las guardas «3 de 3».
  Tus datos la cumplen: `R.1` ya estaba en la corrida `S`, anterior al cambio, y los dos chunks cambiados
  no están en el contexto de `q03`.

**G0-retrieval, reformulada (queda así para cualquier comparación de retrieval entre dos estados):**
ninguno de los chunks cambiados aparece en el contexto entregado de ninguna de las 51 consultas, en
ninguna corrida, antes ni después. Además, las diferencias entre estados no pasan de la variación
observada entre corridas de un mismo estado. Con S, S0, S1, S2 y S3 basta: no hay que repetir nada.
Escríbelo en las decisions con la comprobación de la primera condición.

## Ahora

1. **Paso B autorizado**, tal como está en el 2b, con sus guardas G2, G3, G4 y G5 sin cambios.
2. **Abre una issue** (sin `watch`, milestone F1): el arnés de retrieval reutiliza la caché de vectores
   para los embeddings de las consultas, por texto y modelo, y así una comparación entre estados deja de
   tener ruido del proveedor. No se implementa en S20.
3. Al terminar, `S20-decisions-2c.md`, o una sección nueva en `S20-decisions-2b.md`, como prefieras.
