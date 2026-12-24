# Lote 1 — Arco 1: ampliación de los capítulos 5, 6, 7 y 8

**Acuerdo del autor (23/12/2026):** las ampliaciones de los capítulos publicados por debajo de 2.000 palabras se planifican **en lotes**. Este es el Lote 1, el Arco 1: capítulos **5, 6, 7 y 8**.

## Objetivo

Llevar cada capítulo al rango vigente de capítulo normal (**2.000–2.500**, `07` §LONGITUD y `08` §8) con el mismo criterio que la ampliación del cap. 4:
- sin escenas nuevas ni `***` nuevos si es posible;
- sin personajes con nombre nuevos ni hechos, cifras, horas o lugares nuevos;
- sin relleno: cada añadido paga un objetivo de `07`;
- sin tocar los intocables de cada capítulo ni cambiar canon, secretos ni ganchos;
- corrigiendo de paso los techos de densidad del capítulo si los hubiera (política del autor: corrección capítulo por capítulo, sin pasada global).

## Estado de partida

| Cap | Título | Palabras | `***` | Meta | Estado |
|---:|---|---:|---:|---|---|
| 5 | Lo Que Nunca Pudimos Decir | 1.858 | 7 | 2.100 ±50 | plan pendiente |
| 6 | Señales Sobre la Luna | 1.438 | 3 | 2.100 ±50 | plan pendiente |
| 7 | El Día Más Normal del Mundo | 1.728 | 4 | 2.100 ±50 | plan pendiente |
| 8 | Algo Se Está Acercando | 1.750 | 3 | 2.100 ±50 | plan pendiente |

Techos medidos (capítulos publicados): 5 → `Como si…` 2; 6 → 0; 7 → `Como si…` 2, `demasiado + adjetivo` 1; 8 → `Como si…` 2, `demasiado + adjetivo` 1. `por primera vez`, `—Lo sé.`/`—¿Por qué?`/`—No lo sé.` y `…en el pecho`: 0 en los cuatro.

## Flujo por capítulo

1. `story-architect` → `Revision IA/Arco 1 - Cap NN/plan.md` (plan de ampliación; aquí `plan-ampliacion.md` del cap. 4 como modelo de formato).
2. Revisión del plan por el Orquestador contra la biblia; conflictos o "PROPUESTA DE CAMBIO" → pregunta al autor.
3. Decisiones del autor sobre el plan (si las hay).
4. `novel-writer` → `borrador.md` (candidato; el publicado no se toca).
5. `continuity-editor` y `developmental-editor` en paralelo → `continuidad.md` y `desarrollo.md`.
6. Corrección (máx. 2 rondas) → `line-editor` → QA en staging → aprobación explícita del autor.
7. Publicación (copia idéntica), QA definitivo en el repo, `archivista`, `AGENTS.md`, commit/push si el autor lo pide.

## Criterio de aceptación

- Longitud en la banda **2.100 ±50** (rango vigente 2.000–2.500), medida con `Utilidades/contar-palabras.ps1`.
- 0 bloques de diálogo de 3+ líneas repetidos y 0 problemas de formato (`Utilidades/auditar-duplicados.ps1`).
- Intocables identificados y conservados; techos de densidad dentro de `07`; voces y POV según biblia; sin adelantar secretos.
