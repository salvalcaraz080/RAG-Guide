# S15 — Puesta en producción · Consolidado

> Sesión 15 del máster (M6), seis artículos. **Alcance: desplegable y operable, no desplegado.**
> El despliegue en cloud tiene sesión propia en M6, después de S16 (LLMOps: evaluación,
> observabilidad, safety y coste), porque exponer el sistema sin eso sería operarlo a ciegas.
> Exponerlo sigue siendo decisión de Salva.
>
> **Seis briefs** (1, 2, 2b, 3, 4 y 5), más un commit de cierre (`S15-closing`, pendiente en CC) con
> dos remates de texto del brief 5 y los registros de UAT a `ok`. Rama `s15-llmops`, **sin push
> hasta diciembre**: los minutos de Actions de la cuenta están agotados, y el remoto del CI se
> comprueba entonces con `rerun`.
>
> **Coste real ≈ 0,01 USD:** el smoke dos veces y una consulta cortada a los 5 s. **Suite:** 2.004
> pasados. **Clave del catálogo sin cambio** (`cc22cc5ed0afcc6c`) en toda la sesión.

---

## 1. Qué se construyó

| Brief | Qué | Resultado medido |
|---|---|---|
| 1 | **Producción en Compose:** puertos en loopback; forma de producción en el fichero base y dev en el override; `init` idempotente (migraciones y carga desde artefactos); `uv` fijado; rol de mínimo privilegio; `/health/live` y `/health/ready`; frontera comprobada | Una máquina limpia reproduce la base **fila a fila** (hashes idénticos), sin tokens: 41,6 s la primera vez y 4,4 s la segunda. Navegador → API: 0 peticiones. Telemetría de Streamlit a terceros, apagada |
| 2 | **CI mínimo** (lint, suite y build de imágenes) sin ningún secreto real | En un clon limpio con solo una clave falsa fallaban 3 tests: una fuga de estado de un fixture y dos tests frágiles. Arreglados: 1.945 pasados y 1 saltado con su motivo. Contexto de build: 280,5 MB → 7,5 MB. **Remoto sin probar** (facturación) |
| 2b | Disparadores: `images` solo hacia `main` o a mano, concurrencia por ref, lint de todo el repo | Decisión de Salva, por los minutos |
| 3 | **Operabilidad:** `RUNBOOK.md` con 14 síntomas; `X-Request-ID` de punta a punta; mensajes de error por tipo; smoke test | Ejecutar cada comando del runbook destapó dos instrucciones falsas y un 500 que debía ser 503. Smoke: 0,0023 USD |
| 4 | **Deadline de extremo a extremo:** 120 s por petición, 60 s por intento, sin reintento por timeout, reintento por esquema solo si cabe, 10 s en OpenAI, timeout del front derivado | Antes, los timeouts efectivos eran de **6.000 s** (Router) y 600 s (SDK), sin límite en el servidor. Tope por intento calibrado con 603 intentos (p99 36,6 s). Probado con un corte real a los 5 s: 504 y el intento cancelado |
| 5 | **«How to read an answer»** en About; paso «Check» corregido; test que ata la guía al contrato; `description` en el contrato; timeout del cliente con la cota de los guardrails | El test discrimina: un `GapKind` nuevo lo pone en rojo. Timeout del cliente: 166,5 s frente a un peor caso de 151,5 s |

## 2. Lo que cambió respecto al resumen

| Resumen | Implementación |
|---|---|
| La base se repuebla «desde artefactos versionados» | Están versionados **por huella, no por git**: `data/processed/` (~105 MB) no está en el repo. Una máquina nueva necesita la carpeta. Se aplaza a la sesión de despliegue (artefacto de release con su huella) |
| El rol de la API: `INSERT` y `SELECT` en `feedback` | También `UPDATE`: lo exige el *upsert* de la sustitución de valoraciones |
| Un override de producción | Al revés: **producción en el fichero base y dev en el override**, porque los volúmenes de Compose se fusionan y un override no puede quitar los mounts |
| `/health` comprobaba algo | No comprobaba nada: una API sin base salía sana |
| El id de la petición lo genera la API | **Nace en el front**, y la API lo adopta solo si es un UUID. Si no, un fallo de conexión no tendría referencia |
| Los guardrails, fuera del deadline | Correcto, pero el margen del cliente no los cubría: el cliente pasa a esperar deadline + cota de los guardrails + margen |
| Nueva página de ayuda | Una sección de About: la navegación ya no cabe en móvil |
| CI en cada push | Los minutos se comparten en la cuenta; `images` solo hacia `main` |

## 3. Aprendizajes (candidatos a la Guide)

1. **La frontera pública/privada es la primera decisión de despliegue, y su fondo es el coste.** El
   componente con la clave del LLM nunca es alcanzable desde fuera, y la puerta de coste (auth y
   rate limit) va antes. Se comprueba midiendo: qué orígenes contacta el navegador.
2. **Un corte entre servicios se justifica por un eje.** Lenguaje, escalado, ritmo de cambio o
   seguridad. Con todo en Python, el corte front/API se paga con el ritmo de cambio y la seguridad,
   y la API además es superficie de producto (la consumen los arneses).
3. **Tres resultados en el contrato, no dos:** éxito, éxito degradado y error. Más una referencia
   que nace en el cliente, para que hasta un fallo de conexión se pueda rastrear.
4. **El timeout es un presupuesto de extremo a extremo, y los defaults de las librerías no son un
   presupuesto.** Medido: 6.000 s por llamada. El orden es deadline → intento (calibrado con el p99
   medido) → sin reintento por timeout en el mismo despliegue → reintento solo si cabe → el cliente
   espera el peor caso del servidor más un margen, calculado a partir de las constantes.
5. **En un RAG, la base vectorial poblada es un dato derivado.** Se reconstruye de forma
   determinista desde embeddings precalculados, con un `init` idempotente por huella. Lo que lleva
   backup son los datos primarios (feedback). Y el artefacto derivado tiene que guardarse en algún
   sitio: el volumen no basta, y git tampoco si es grande.
6. **Liveness y readiness tienen alcances distintos, y ninguno llama al modelo.** Una excepción de
   conexión del driver puede escapar de la capa de errores del ORM: el readiness tiene que
   capturarla, o la sonda tira la API con un 500.
7. **CI sin credenciales reales prueba que el mock es completo,** y ejecutar la suite en el entorno
   mínimo destapó una fuga de estado entre tests que en local nunca se veía.
8. **Un runbook con comandos sin ejecutar miente.** Ejecutarlos todos encontró dos instrucciones
   falsas (`compose ls` sin `-a`, `up --wait` con un `init` fallado) y un error mal clasificado.
9. **El smoke test comprueba estructura, no calidad, y no puede pasar por el catálogo.** Aborta si
   la pregunta es servible desde el catálogo y exige `served_from=live` y coste > 0.
10. **La documentación de usuario de un RAG declara qué no garantiza la verificación,** y un test la
    ata al contrato para que no se pudra.

**Del máster, no ejercitado aquí** (entra en la Guide como nodo de decisión): síncrono frente a
asíncrono con su disparador, dónde desplegar (PaaS frente a Kubernetes), la trampa de réplicas
con estado en memoria y los secretos en un gestor frente a variables de entorno.

**Para S16, no para la Guide todavía:** la puerta de evaluación disparada por la huella de lo que
cambia la salida, y la «quinta promesa» (la calidad se sigue midiendo en producción).

**De proceso (no a la Guide):**
- Un brief corregido después de que CC lo hubiera leído no se aplicó: la corrección se hace en un
  brief nuevo, no editando uno ya entregado.
- Los minutos de Actions son de la cuenta, no del repo.

## 4. Abierto y deuda

- **Remoto del CI** (diciembre): `workflow_dispatch` sobre `s15-llmops` y `rerun` de
  `s15-ci-redcheck`, comprobar verde y rojo, y borrar la rama temporal. Después, el merge a `main`
  (Salva).
- **`data/processed/` fuera de git:** artefacto de release con su huella. En la sesión de despliegue.
- **Sesiones en memoria** (H10): se retoman al desplegar con más de una réplica o si se observan
  reinicios a mitad de uso.
- **Duración de intento del fallback:** sin medida (0 fallbacks en 603 intentos). Hereda los 60 s.
- **Fixtures de UI anteriores a pre-M6b**, con el encabezado de hueco viejo. Cuando se vuelva a
  tocar la UI.
- **Para S16:** monitorización de calidad, puerta de evaluación en CI, moderación de los
  comentarios del feedback, alertas de coste y juez de soporte por cita.
- **Para la sesión de despliegue:** auth, rate limiting, réplica única o sesiones compartidas,
  gestor de secretos y backup de los datos primarios.
