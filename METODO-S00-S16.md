# Cómo se trabajó hasta S16 (máster, may–nov 2026)

**Marco.** Un máster de RAG y agentes (S00–S16) era el temario. Cada sesión aplicaba sobre RAG-ECSS lo que enseñaba el módulo (M1 Fundamentos → M6 Producción) y destilaba lo aprendido en la RAG Guide.

**Roles.** Claude Chat decidía (arquitectura, lectura crítica del máster, juicio de producto). Claude Code ejecutaba (código, tests, mediciones, UAT, docs, commits). Salva solo intervenía en los puntos de parada: segunda pasada real, merge a `main`, decisiones de producto y operaciones irreversibles. Desde pre-M6, el chat encadenaba los pasos sin esperar aprobación.

**Ciclo de seis pasos por sesión.**
1. Revisión teórica del material del máster, contrastando sus snippets con la implementación.
2. Resumen (`SNN-resumen`).
3. Briefs, de una funcionalidad y una variable cada uno. CC implementa, mide, hace la UAT y commitea.
4. Extracción y juicio de la UAT por el chat.
5. Consolidación (`SNN-consolidado`).
6. Destilación a la Guide, solo de lo graduado.

**Disciplinas.** Medir y reparar en briefs separados. Guardas preregistradas: si una falla, CC para. Una pasada real por brief, con el coste declarado. Anotación ciega con subagentes que no ven el repo. Ningún agente escribe una aceptación humana. Auditorías read-only entre módulos (pre-M3, pre-M4).

**Resultado al cierre.** 2.163 tests, la evaluación aceptada (`cc22cc5ed0afcc6c`) y la Guide en las fases 0–7, con lo no ejercitado marcado *(not exercised here)*.

**Por qué cambia.** Sin máster no hay temario que decida qué toca: desde S17 lo decide el producto (`ROADMAP.md`). Las instrucciones de esta etapa siguen en la historia de git de `PROJECT-INSTRUCTIONS.md`.
