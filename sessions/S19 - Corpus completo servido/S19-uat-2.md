# S19 · UAT del brief 2 — `/search` sobre los 202 documentos

Sin generación. `POST /api/v1/search`, `k = 10`, modo `vector`, contra `rag_ecss_202` (huella `6ad0d64cd2977082`). Respuestas guardadas en `data/groundtruth/generation/runs/uat_s19_2_20261209.json`; registros `S19-2-search-q1..q3` con `verdict = pending`: el juicio lo pone el chat.

## q1 · What are the requirements for thermal coatings?

| # | documento | cláusula | tipo | primeras palabras |
|---|---|---|---|---|
| 1 | ECSS-E-ST-32-08C Rev.1 | 4.3.6 | note | Thermal barrier coatings are used to retard component heating due to high heat fluxes. |
| 2 | ECSS-E-ST-32-08C Rev.1 | 4.3.6 | requirement | The thermal barrier coating shall not spall. |
| 3 | ECSS-E-HB-32-20 Part 6A | 76.5.1 | section | Depending on the intended application, coatings can be used to provide the required environmental |
| 4 | ECSS-E-HB-32-20 Part 6A | 74.1 | section | Protective coatings are important in high‐temperature applications. As their development and processing are application |
| 5 | ECSS-E-HB-32-20 Part 5A | 48.9.2 | section | Numerous types of coatings have been developed to combat aggressive environments. The work continues |
| 6 | ECSS-E-HB-32-20 Part 6A | 74.8.4 | section | Improvements are being made in coating technology for different substrate alloys, Ref. [74‐21], [74‐22], |
| 7 | ECSS-E-HB-32-20 Part 6A | 74.4.3.3 | section | TBC formulations are designed to provide thermal insulation to the substrate and are usually |
| 8 | ECSS-E-HB-32-20 Part 5A | 48.12.1 | section | The objective of thermal barrier coatings (TBCs) is to provide protection to selected regions |
| 9 | ECSS-E-HB-31-01 Part 6A | 4 | section | From Touloukian, DeWitt & Hernicz (1972) [126]. The basic requirement for a coating to |
| 10 | ECSS-E-HB-32-20 Part 5A | 48.12.2 | section | TBCs normally comprise of three layers, as shown in Figure 48.12.1. Ceramic ~0.4 mm |

## q2 · How is the margin of safety of a bolted joint calculated?

| # | documento | cláusula | tipo | primeras palabras |
|---|---|---|---|---|
| 1 | ECSS-E-HB-32-23A Rev.1 | 7.8.2 | table | [Equation (image): ECSS-E-HB-32-23A_Rev.1#7.8.2::f1] / [7.8.1] |
| 2 | ECSS-E-HB-32-23A Rev.1 | 5.3.2 | table | [Equation (image): ECSS-E-HB-32-23A_Rev.1#5.3.2::f1] / [5.3.1] |
| 3 | ECSS-E-HB-32-23A Rev.1 | 7.8.2 | section | The MoS for joint separation is not intended to cover the case of slipping |
| 4 | ECSS-E-HB-32-23A Rev.1 | 4.2.2.1 | section | Depending on the category of joint, the user is directed to the appropriate section, |
| 5 | ECSS-E-HB-32-23A Rev.1 | 5.3.2 | section | It is important to demonstrate positive values for all MoS that are applicable to |
| 6 | ECSS-E-HB-32-23A Rev.1 | 7.9.2 | section | The margins of safety for external load criteria are all based on the fastener |
| 7 | ECSS-E-HB-32-23A Rev.1 | 7.9.2 | table | [Equation (image): ECSS-E-HB-32-23A_Rev.1#7.9.2::f5] (for yield failure) / [7.9.4] [Equation (image): ECSS-E-HB-32-23A_Rev.1#7.9.2::f6] (for ultimate failure) |
| 8 | ECSS-E-HB-32-23A Rev.1 | 7.9.2 | table | [Equation (image): ECSS-E-HB-32-23A_Rev.1#7.9.2::f3] (for yield failure) / [7.9.2] [Equation (image): ECSS-E-HB-32-23A_Rev.1#7.9.2::f4] (for ultimate failure) |
| 9 | ECSS-E-HB-32-23A Rev.1 | 6.5 | table | [Equation (image): ECSS-E-HB-32-23A_Rev.1#6.5::f5] / [6.5.3] |
| 10 | ECSS-E-ST-32C Rev.1 | 4.5.16 | requirement | MOS shall be computed by accounting for interactions of different types of failures (e.g. |

## q3 · What is the derating of ceramic capacitors?

| # | documento | cláusula | tipo | primeras palabras |
|---|---|---|---|---|
| 1 | ECSS-Q-ST-30-11C Rev.2 | 6.2.2 | section | Table 61: Derating of parameters for capacitors family-group code 01-01 and 01-02 [Figure (ECSS-Q-ST-30-11C_Rev.2#6.2.2::f1)] |
| 2 | ECSS-Q-ST-30-11C Rev.2 | 6.2.2 | requirement | Parameters of capacitors from family-group code 01-01 and 01-02 shall be derated as per |
| 3 | ECSS-Q-ST-30-11C Rev.2 | 6.6.2 | requirement | Parameters of capacitors from family-group code 01-06 shall be derated as per Table 65. |
| 4 | ECSS-Q-ST-30-11C Rev.2 | 6.6.2 | section | Table 65: Derating of parameters for capacitors family-group code 01-06 [Figure (ECSS-Q-ST-30-11C_Rev.2#6.6.2::f1)] |
| 5 | ECSS-Q-ST-30-11C Rev.2 | 6.2.3 | requirement | The dV/dt rating capability of the capacitors shall be respected. |
| 6 | ECSS-Q-ST-30-11C Rev.2 | 6.7.2 | section | Table 66: Derating of parameters for capacitors family-group code 01-07 [Figure (ECSS-Q-ST-30-11C_Rev.2#6.7.2::f1)] |
| 7 | ECSS-Q-ST-30-11C Rev.2 | 6.7.2 | requirement | Parameters of capacitors from family-group code 01-07 shall be derated as per Table 66. |
| 8 | ECSS-Q-ST-30-11C Rev.2 | 6.5.2 | section | Table 64: Derating of parameters for capacitors family-group code 01-05 [Figure (ECSS-Q-ST-30-11C_Rev.2#6.5.2::f1)] |
| 9 | ECSS-Q-ST-30-11C Rev.2 | 6.5.2 | requirement | Parameters of capacitors from family-group code 01-05 shall be derated as per Table 64. |
| 10 | ECSS-Q-ST-30-11C Rev.2 | 6.9.2 | section | Table 68: Derating of parameters for capacitors family-group code 01-11 [Figure (ECSS-Q-ST-30-11C_Rev.2#6.9.2::f1)] |

## Veredicto del chat (2026-12-09)

**Desviación:** las preguntas q1 y q3 no son las que fijó el brief. Pedía «What thermal control coatings
are used for spacecraft radiators and what are their absorptance and emittance?» y «What are the
derating rules for ceramic capacitors?». Se juzga lo que se ejecutó, y las originales pasan al golden set
v4 (brief 3).

| Registro | Veredicto | Por qué |
|---|---|---|
| `S19-2-search-q1` | **partial** | Devuelve barreras térmicas de alta temperatura (E-ST-32-08C, E-HB-32-20), legítimas pero de otro dominio. Del control térmico solo aparece E-HB-31-01 Part 6A en el puesto 9. La pregunta es ambigua, y ninguna de las dos lecturas sale dominante |
| `S19-2-search-q2` | **ok** | 9 de 10 en E-HB-32-23A Rev.1 (uniones atornilladas), con las cláusulas del MoS, y E-ST-32C 4.5.16. Las dos primeras son tablas cuya fórmula es una imagen (`[Equation (image)]`). Es un límite conocido (#17) |
| `S19-2-search-q3` | **ok** (retrieval) | 10 de 10 en Q-ST-30-11C Rev.2, las tablas y los requisitos de derating de condensadores. **Hallazgo:** las tablas de derating son imágenes en el DOCX, y el texto citable no tiene sus valores. Issue nueva **#83** |
