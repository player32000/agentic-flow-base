# Plantilla — Flujo Base de ingeniería agéntica

Plantilla para iniciar proyectos nuevos trabajando con agentes de forma
estructurada, sin caer en *vibe coding*, pero reconociendo que las ideas crecen
de forma no lineal mientras se describen.

## Cómo usarla

1. En GitHub: botón **"Use this template"** → crea un repo nuevo con esta
   estructura.
2. Empezá por `docs/00-origen.md`: contale a tu agente la idea tal cual la
   tenés, aunque sea imprecisa. Esa fase (0/Ideación) es para pensar en voz
   alta, no para construir.
3. Cuando sientas que la idea maduró, decilo explícitamente y pasá a
   `docs/spec.md` (Fase 2 de `AGENTS.md`).
4. El resto del flujo (`qa.md`, `stories.md`, `stack.md`, Walking Skeleton,
   ciclo por historia) sigue el orden de `AGENTS.md`.

## Orden de lectura de los documentos

| Documento | Para qué sirve | Cuándo se escribe |
|---|---|---|
| `AGENTS.md` | El flujo completo, fase por fase | Se lee siempre primero |
| `docs/glosario-plantilla.md` | Qué significa cada término técnico que usa `AGENTS.md`, y cuándo aplica o no | Se consulta antes de la Fase 3, y cada vez que haya duda |
| `docs/00-origen.md` | La idea, en palabras originales, según va creciendo | Fase 1 — vivo hasta que se congela |
| `docs/glosario-proyecto.md` | Términos del dominio del proyecto (no de ingeniería) | Fase 1 — vivo |
| `docs/spec.md` | Problema, usuario, alcance — derivado del origen | Fase 2 |
| `docs/qa.md` | Preguntas abiertas de la revisión cruzada | Fase 2 |
| `docs/stories.md` | Historias chicas con criterios verificables | Fase 2 |
| `docs/stack.md` | Stack cerrado y confirmado | Fase 2 |
| `docs/decisiones.md` | ADRs — el "por qué" de cada decisión | Continuo, desde Fase 2 |
| `.github/PULL_REQUEST_TEMPLATE.md` | Checklist de cierre de ciclo, aplicado a cada PR | Fase 5 |

## Qué NO incluye esta plantilla

No incluye lógica de ningún proyecto particular. Los ejemplos de patrones de
arquitectura o frontend (ej. hexagonal, Atomic Design) que se mencionan en
`glosario-plantilla.md` son ilustrativos — cada proyecto fija los suyos en la
Fase 3, según corresponda.
