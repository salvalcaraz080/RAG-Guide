# S19 — Corpus completo servido (F1 del roadmap, segunda parte)

**Fase:** F1. **Objetivo:** que el sistema responda sobre los 202 documentos, con la calidad medida y
aceptada. **Estado final demostrable:** una pregunta de un dominio nuevo (por ejemplo, térmico o
estructuras) se responde con citas verificadas desde la base de 202, y la puerta de evaluación está
`OPEN` sobre ese corpus.

**S19 se parte, como anticipaba S18.** Versiones (#16), enlace a la fuente y figuras (#17) pasan a S20.
No mueven embeddings ni necesitan esta evaluación, y S19 ya lleva anotación, pasada real y aceptación.

## Medida de cumplimiento

- 202 documentos en la base y 0 fugas `processed → chunks`.
- Golden set ampliado a los dominios nuevos, con medición de retrieval `VALID`.
- Evaluación aceptada por Salva sobre el corpus completo, sin regresión en las consultas del CORE.
- Latencia de la búsqueda exacta medida con ~67.000 vectores.

## Lo que se comprobó al planificar (sobre `data/diagnostics/s18j`)

1. **No hay que remapear los juicios.** El consolidado de S18 lo daba por necesario, pero los 1.203 se
   anclan a `(documento, cláusula)`, no al `chunk_id`. Las 1.203 cláusulas siguen existiendo y las 683
   citas de evidencia están literales en un solo chunk nuevo (comparación sin puntuación ni mayúsculas).
2. **El problema del golden set es otro: ha quedado incompleto.** Se anotó contra 26 documentos. Las
   cláusulas relevantes de los 176 nuevos no están juzgadas.
3. **El conjunto de abstención ha caducado en parte.** a03 (par de apriete), a04 (motores cohete) y a06
   (dosis ionizante) son `out_of_corpus` para 26 documentos; con 202 probablemente tienen respuesta. Hay
   que reverificarlos y, si la tienen, sacarlos del conjunto.
4. **Dos medidas de «más de 512 tokens».** S18 da 2.396. Con el `token_count` guardado (texto embebido,
   con cabecera) son 4.697: 3.398 secciones, 1.195 tablas, 73 notas, 28 requisitos y 3 términos. El tope
   se aplica al texto sin cabecera y después se suma la cabecera. El brief 1 fija una sola definición.
5. **Q-ST-70-40C tiene un 72 % de cobertura contra el PDF,** el mínimo de los 202 (el siguiente, 81 %). Hay
   que explicarlo antes de fijar el suelo de la puerta.

## Decisiones

- **Sin `chunk_id` estructural** (cambia el anticipo de S18). Se quería para conservar juicios y vectores
  entre revisiones. Los juicios van por cláusula, y los vectores se reutilizarán por el hash del texto
  embebido (#16), sin depender del id. *Gatillo para reabrirlo:* algo persistente que referencie chunks y
  deba sobrevivir a una revisión.
- **Las tablas conservan la etiqueta por celda.** S18 proponía repetir la cabecera en cada trozo. Donde
  hay cabecera declarada, cada fila ya lleva sus etiquetas y se entiende sola. Basta con cortar entre
  filas, y las citas de tabla ya juzgadas siguen casando. *Se paga* con más tokens por tabla.
- **Ventana de 512 tokens reales sobre el texto embebido.** El tokenizador real no cuesta nada ahora
  porque se re-embebe todo; caracteres / 4 falla sobre todo en las tablas numéricas.
- **Los 202 se cargan en una base nueva, al lado de la de 26.** No se borra nada, la vuelta atrás es
  cambiar de base y se puede comparar antes y después. *Alternativa descartada:* `TRUNCATE` y recarga.
- **Sin índice vectorial de entrada.** Se mide la búsqueda exacta; HNSW solo si la latencia lo pide.
- **Puerta de cobertura con suelos absolutos:** Word, 80 % del PDF en los chunks; PDF, 95 %. Una excepción
  solo entra con su causa escrita.

## Briefs previstos

| # | Qué | Issues | Coste |
|---|---|---|---|
| 1 ✓ `60ca68a` (`ok`) | **Troceo final e higiene**, sin promover. 69.157 chunks, 14 sobre 512 (todos requisitos o términos), 683/683 citas en un chunk; G5 aceptada por cláusula | #15 (#14 cierra en el 2) | 0 USD |
| 2 ✓ `cff9911` (`ok`; coste real 0,42–0,62 USD por la parada del NUL) | **Promoción:** puerta de cobertura, manifiesto de 202, embebido, base nueva, retrieval y latencia | — | ~0,22 USD de embeddings |
| 3 ✓ `f2ef6ac` (`ok`; v4 51 consultas `VALID`, abstención v3 23 casos, CORE 0,348 → 0,346) | **Conjuntos de evaluación:** golden set v4 (fórmulas, figuras, tablas, dominios nuevos), abstención de más de 20 casos y multiturno. CC exporta; anota un subagente aislado; CC importa | #18–#22 | 0 USD de generación |
| 4 (`S19-brief-4.md`; medición `ok`, no aceptada: #85) | **Evaluación real** sobre los 202: CORE sin regresión, G3 0,87 (#86) | #23–#25 | 0,58 USD |
| 5 ✓ `8529b80` (`ok`; aceptada: CORE 0,87/0,81, `verified` 1,00, abstención 0,88) | **#85 (signos menos), re-embebido, evaluación de aceptación y UAT** | #85, #23–#25 | 0,81 USD |
| 6 (`S19-brief-6.md`) | **Cierre:** veredictos, base servida de 202, docs | — | 0 USD |

El brief 2 espera al veredicto del 1: embeber fija el troceo.

## Paradas de Salva previstas

- **Antes del brief 2:** pasar el manifiesto de 26 a 202, que descongela `corpus/`.
- **Tras el brief 4:** aceptar la evaluación (`accepted.json`) y mergear la PR.

## Riesgos

- **Dilución del retrieval.** `top_k` sigue en 10 con cinco veces más chunks, y los handbooks nuevos
  compiten con el CORE en preguntas genéricas. Es el riesgo principal; se mide en el brief 2 antes de
  pagar generación.
- **Coste de anotación:** las 29 consultas necesitan juicios sobre documentos nuevos.
- **La base de 202 cambia la huella:** la puerta queda cerrada desde el brief 2 hasta la aceptación.

## Guide

Candidatos, si los números lo sostienen: identidad del juicio por cláusula frente a por chunk al
re-trocear; caducidad de los casos de abstención al crecer el corpus; efecto de quintuplicar el corpus
con `top_k` fijo.
