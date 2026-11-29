# S17 — Reorganización post-máster · Consolidado

> Primera sesión sin máster (F0 del roadmap). Tres briefs y una auditoría previa, en la rama
> `s17-reorganizacion`. Coste LLM real: **0,0031 USD** (un humo). Suite: **2.182 en verde**.

## 1. Qué se hizo

| Paso | Resultado |
|---|---|
| Auditoría read-only | 2 hallazgos S1 (sin auth/rate limit; soporte de la afirmación sin juez), unos 90 hallazgos en 5 ejes, triaje del chat |
| Roadmap | F0 Reorganización → F1 Corpus completo → F2 Valor para ECSS → F3 Presentación → F4 Tras la respuesta. Premisa: ESA/ECSS como cliente |
| Instrucciones | Las del proyecto, reescritas sin máster. `METODO-S00-S16.md` deja la traza del método anterior |
| Brief 1 | **75 issues** en 5 milestones (26 `watch`); `CLAUDE.md` de 626 a 240 líneas; cifras vivas en `ARCHITECTURE.md` §0; 10 citas al máster fuera del código; 25 scripts a `archive/`; base de dev en `0008`; `LLM_FALLBACK_MODEL` en la clave |
| Brief 2 | 26 veredictos `ok` transcritos al registro; `records check --closed` como guarda de cierre |
| Brief 3 | `accepted carry` y `catalog rekey` con la lista blanca `CARRY_ALLOWED`; aceptación heredada `cc22cc5ed0afcc6c` → `bd42221b07a23663`, firmada por Salva; Project con 5 estados |

## 2. Hallazgos que cambiaron el plan

- **`main` ya tenía S15 y S16,** y el CI remoto no fallaba por minutos, sino por facturación. El handoff
  de S16 estaba mal en los dos puntos.
- **Legal:** las condiciones de ECSS prohíben reproducir sin consentimiento de ESA. No hay URL que
  sirva cláusulas a terceros, y lo primero que se presenta es a la propia ESA.
- **El corpus completo son 202 documentos activos,** no 26, y 31 de ellos solo existen en PDF. Ahí entra
  la decisión de OCR, dentro de F1.
- **Las 26 UAT «pendientes» ya estaban juzgadas.** Lo que faltaba era transcribirlas: era un fallo de
  proceso, no de juicio.

## 3. Aprendizajes

**Para la Guide:**
1. **Una cifra viva vive en un solo sitio.** Los desvíos que encontró la auditoría (golden set, 204
   chunks, tope, ramas) eran cifras copiadas en 3–5 docs, no decisiones mal documentadas. La regla de
   «una decisión, un sitio» no bastaba: hay que extenderla a las cifras. Medida de la regla: la próxima
   auditoría.
2. **Arrastrar una aceptación solo por lista blanca.** Cuando un componente entra en la identidad sin
   mover la salida evaluada, regenerar es gastar sin señal. Pero un «aceptar igualmente» genérico
   abre una puerta trasera a la puerta. El término medio es una lista cerrada de componentes
   heredables, el rastro (`carried_from`) y la firma humana.

**De proceso (no van a la Guide):**
- El veredicto escrito en un `.md` no existe para las herramientas hasta que está en el registro. Por
  eso el cierre ejecuta `--closed`.
- Un handoff escrito de memoria puede estar mal: la sesión siguiente lo verifica contra el repo.

## 4. Estado del roadmap

**Criterio de salida de F0:**
- `CLAUDE.md` en unas 200 líneas ✓ (240, aceptado).
- Cero desvíos conocidos ✓.
- Cifras vivas en un solo sitio ✓.
- **CI remoto en verde:** ✓ en la rama (`b3e9e3f`). Primera evidencia remota de que la puerta muerde: el
  push del brief 2 salió en rojo porque el gate estaba cerrado antes del `carry`, como se esperaba.
  PR **#76**, pendiente de que Salva la mergee.

Issues: #1–#7 cerradas por los commits de la rama, al mergear. Quedan #8–#11 (de Salva): facturación,
límites, tag y ramas.

## 5. Guide

Entran los dos aprendizajes del §3 en el método transversal. Ninguna fase cambia.
