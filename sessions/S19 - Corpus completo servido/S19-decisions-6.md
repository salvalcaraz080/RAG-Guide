# S19 · Decisiones del brief 6 — cierre: veredictos, base servida de 202 y documentación

**Estado:** hecho. Coste real: **0 USD**. Rama `s19-corpus-servido` sobre `8529b80`, un commit.

## Precondición
`accepted.json` con `accepted_by` de Salva (2026-12-17): `accepted.py check` → MATCHES
(`9448c8a6b0a3a863`); `gate` → **OPEN**.

## Tareas
1. **Veredictos transcritos** a `records.jsonl` (7 filas, `judge = chat`): q1 y q2 `partial`
   (`retrieval_miss`, `title_not_in_prompt`), q5-t3 `ko` (`topic_carryover`, #84), q3, q4, q5-t1 y q5-t2
   `ok`. `records check --closed S19` → **0 pending**.
2. **Gate/check:** OPEN con la clave de la evaluación aceptada.
3. **Base servida = `rag_ecss_202`:** `docker-compose.yml` (`SERVED_DB` por defecto `rag_ecss_202`, y
   `POSTGRES_DB` lo toma para que un volumen nuevo arranque con ella), `.env.example`, `.env`
   (`SERVED_DB`, `SERVED_PROCESSED_DIR=./data/processed` y `DATABASE_URL` del host a `rag_ecss_202`) y RUNBOOK §12.
   Pila recreada: el API apunta a `rag_ecss_202`, `GET /api/v1/standards` → **202**, `scripts.smoke`
   PASSED (11 citas verificadas de 11). `rag_ecss` (26) y `rag_ecss_202_pre_hyphen` **no se tocan**;
   borrarlas es de Salva. Los comandos `psql` de `RUNBOOK.md` apuntan ahora a la base servida.
4. **Catálogo:** con la clave vigente `catalog check` → 13 entradas, 13 no válidas (con el `DATABASE_URL`
   del host aún en `rag_ecss` el check daba 0 no válidas: era la huella de la base de 26). `GET /examples`
   devuelve `valid: false` en las 11 ofrecidas; el front las filtra (`offered_examples`), pinta la pantalla
   sin ejemplos y sin error (comprobado con Playwright, muestra «202 ECSS standards»). **No regenerado.**
   Deuda: #88 (S20).
5. **Docs:** ARCHITECTURE §0 (documentos, chunks, huella, versión, evaluación aceptada, puerta, catálogo)
   y §7 (se retira «troceo no servido»; entra el catálogo sin válidas), `SERVED_*` en §6, `.claude/CLAUDE.md`,
   RUNBOOK y CHANGELOG 0.113.0. Retrieval de referencia, golden v4, abstención v3, ventana y latencia ya
   estaban al día.

## Verificación
`ruff check .` limpio; `pytest` 2388 passed; `accepted.py gate` OPEN.

## Notas
- Un clone nuevo sirve 202 solo con `data/processed/` de 202 copiada (la carpeta no está en git, #41).
- No se tocó prompt, defaults, catálogo, `accepted.json` ni se borró ninguna base.
