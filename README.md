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
4. Antes de pasar de fase o de historia, usá
   `docs/checklist-verificacion.md`: es para tu revisión, no para que el agente
   la marque por vos.
5. El resto del flujo (`qa.md`, `stories.md`, `stack.md`, Walking Skeleton,
   ciclo por historia) sigue el orden de `AGENTS.md`.

## Orden de lectura de los documentos

| Documento | Para qué sirve | Cuándo se escribe |
|---|---|---|
| `AGENTS.md` | El flujo completo, fase por fase | Se lee siempre primero |
| `docs/glosario-plantilla.md` | Qué significa cada término técnico que usa `AGENTS.md`, y cuándo aplica o no | Se consulta antes de la Fase 3, y cada vez que haya duda |
| `docs/checklist-verificacion.md` | Verificación humana con evidencia antes de avanzar de fase o historia | La persona la revisa en cada punto de control |
| `docs/00-origen.md` | La idea, en palabras originales, según va creciendo | Fase 1 — vivo hasta que se congela |
| `docs/glosario-proyecto.md` | Términos del dominio del proyecto (no de ingeniería) | Fase 1 — vivo |
| `docs/spec.md` | Problema, usuario, alcance — derivado del origen | Fase 2 |
| `docs/qa.md` | Preguntas abiertas de la revisión cruzada | Fase 2 |
| `docs/stories.md` | Historias chicas con criterios verificables | Fase 2 |
| `docs/stack.md` | Stack cerrado y confirmado | Fase 2 |
| `docs/decisiones.md` | ADRs — el "por qué" de cada decisión | Continuo, desde Fase 2 |
| `.github/PULL_REQUEST_TEMPLATE.md` | Checklist de cierre de ciclo, aplicado a cada PR | Fase 5 |

## Ejemplo resuelto

`docs/ejemplo/` muestra un caso ficticio chico ya completado (origen, historia
y ADR), para ver el nivel de detalle esperado antes de escribir el tuyo.

## Escala según el proyecto

No todas las reglas pesan igual en un script de un fin de semana que en un
sistema con colaboradores — ver la sección "Escala según tamaño del proyecto"
al inicio de `AGENTS.md` antes de aplicar ADR y auditorías al pie de la letra.

## Qué NO incluye esta plantilla

No incluye lógica de ningún proyecto particular. Los ejemplos de patrones de
arquitectura o frontend (ej. hexagonal, Atomic Design) que se mencionan en
`glosario-plantilla.md` son ilustrativos — cada proyecto fija los suyos en la
Fase 3, según corresponda.
