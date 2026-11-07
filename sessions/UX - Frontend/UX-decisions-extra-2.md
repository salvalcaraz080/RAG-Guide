# UX — Feedback de Salva tras el brief 7

> Fuera de brief y sin coste. Solo frontend. Cinco peticiones de Salva, hechas tal cual.

| Petición | Qué se hizo | Nota |
|---|---|---|
| Quitar «See which standards are indexed» | Fuera del estado vacío: la página está en la navegación | **Se queda** el mismo enlace del aviso `routing_filter_empty` («Nothing was found in the standards your question names…»), que solo sale cuando el estándar nombrado no dio nada y lleva al lector justo a lo que necesita. Si sobra también, es una línea |
| Quitar «ECSS · European Cooperation for Space Standardization» | Fuera de la banda (`hero.html`, con su CSS) | «Independent tool, not affiliated with ECSS or ESA» se queda |
| Quitar la página «Examples» | Fuera la página, su buscador (`match_examples`), el diálogo «Start a new conversation with this example?» y la URL `/examples`. Los ejemplos solo están en «Start from an example» | Como solo se ofrecen antes de la primera pregunta, el diálogo de confirmación ya no tiene caso |
| Quitar «All examples» | Fuera | — |
| Una respuesta del catálogo no se distingue en producción | En producción, la espera es la misma que la de una generación: «Searching the standards and writing the answer… N s (usually 10–20 s)» con el contador corriendo. La línea de estado no lleva «Precomputed» y muestra la latencia que vio el lector | **Se mantiene el suelo de 5 s**, para que no responda al instante, y la latencia se mide al final de la espera. En dev sigue diciendo lo que es: «Loading a reviewed answer…» y «Precomputed». El contrato no cambia: `served_from` sigue en la respuesta de la API |

## Verificación

- Suite en verde.
- En el navegador, contra el front de producción y el backend real, con un ejemplo del catálogo:
  - la espera mostró la etiqueta de generación de 0 a 5 s;
  - la página no tiene «Precomputed»;
  - la línea de estado dice «5.0 s»;
  - la banda ya no lleva la línea de ECSS;
  - la navegación tiene tres páginas.
