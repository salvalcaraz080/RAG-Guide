# Revisión de la RAG Guide al cierre del máster (chat)

Es la mitad no-código de la auditoría post-máster. Estado revisado: `RAG-GUIDE.md` en `main` @ `36e2215`.

## Qué sobrevive sin cambios

- **La estructura ya va por fases del producto, no por módulos del máster.** Las fases 0 a 7 y el
  método transversal siguen la madurez del proyecto. Por eso el fin del máster no rompe el esqueleto:
  el «Programa del máster» de las instrucciones se puede retirar sin tocar la Guide.
- El esquema de las entradas (Madurez, Condición de aplicabilidad, Señal disparadora) y la marca
  *(not exercised here)* siguen sirviendo tal cual.

## Hallazgos

| ID | Hallazgo | Disposición |
|---|---|---|
| G-1 | **Tamaño: 2.820 líneas, muy desigual.** Por fases, en líneas: 0: 18 · 1: 56 · 2: 122 · 2.5: 188 · 2.7: 109 · 3: 121 · **3.5: 744** · 3.8: 210 · **4: 589** · 5: 198 · 6: 161 · 7: 153 · método transversal: 124. Las fases 3.5 y 4 suman casi la mitad. | Pasada de convergencia cuando el roadmap esté fijado, no antes. Objetivo: que una fase quepa en una lectura. |
| G-2 | **Cuatro referencias al «course»** (líneas 74, 227, 2095 y 2739). Son comparaciones con el temario que pierden su referente. | Reformular en la pasada de convergencia: la práctica se queda y el contraste con el curso sale. |
| G-3 | **19 nodos *(not exercised here)*.** Después del máster, varios son trabajo candidato del producto: dónde desplegar, estado en memoria frente a réplicas, llamadas síncronas o asíncronas, y escalado a humano. | Cada nodo que se ejercite pierde la marca y gana sus números. Los que no se ejerciten se quedan como están. |
| G-4 | **La Guide pierde su fuente principal.** Sin sesiones del máster, ya no entra teoría nueva por el temario. | La regla pasa a ser: entra solo lo que el producto ejercita y mide, o un nodo de decisión que el producto ha tenido delante de verdad. Va a las instrucciones nuevas. |
| G-5 | **No hay versión congelada del estado de fin de máster.** | Etiquetar `RAG-Guide` como `v1.0-master` antes de la pasada de convergencia. Lo hace Salva, porque es git. |

## Lo que no se hace ahora

No se reescribe ninguna sección. La pasada de convergencia (G-1 y G-2) se hace después del roadmap,
porque el roadmap decide qué fases van a crecer.
