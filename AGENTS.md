# AGENTS.md — Flujo Base para proyectos nuevos

Plantilla de ingeniería de software agéntica. Pensada para alguien que piensa de forma
expansiva (una idea chica crece en espiral mientras se describe), no lineal — por eso
la Fase 0 existe y se trata distinto al resto.

Antes de usar esta plantilla en un proyecto nuevo, leé `docs/glosario-plantilla.md`:
ahí está definido cada término técnico que aparece abajo, con su "qué es / qué no es /
cuándo aplica", para que no quede a interpretación libre.

## Escala según tamaño del proyecto

No todas las reglas pesan igual en un script de un fin de semana que en un sistema
con varios colaboradores. Antes de empezar, declarar la escala en `docs/stack.md`:

- **Chico** (prototipo, script personal, prueba de concepto): Fases 0, 1 y 4
  completas. ADR solo para decisiones que de verdad serían caras de revertir
  (ej. elegir base de datos). Auditoría de seguridad liviana (manejo de
  secretos y de archivos), sin subagente dedicado — una revisión propia del
  diff alcanza.
- **Mediano** (proyecto con uso real, un colaborador más o pensado para durar):
  todas las fases como están escritas abajo, ADR para cualquier decisión de
  stack o arquitectura, auditoría con subagente de solo lectura.
- **Grande** (varios colaboradores, producción, datos sensibles): todas las
  fases + ADR por cualquier decisión reversible, no solo las caras + auditoría
  de seguridad completa según la tabla de aplicabilidad.

Esta escala es una decisión explícita, no un supuesto — se anota en
`docs/decisiones.md` igual que cualquier otra, y se puede subir de escala a
mitad de proyecto si crece (nunca bajarla "para ir más rápido" sin anotarlo).

---

## 0. Reglas de operación (no negociables, para todo proyecto)

- Prohibido *one-shot* o *vibe coding* en código mantenible.
- No adelantar fases: si el agente propone implementar la Historia 1, o escribir
  código de cualquier tipo, antes de tiempo — frenarlo. Esto incluye la Fase 0:
  ideación no es construcción.
- Si el agente detecta ambigüedad que bloquea avanzar, debe escribir la pregunta en
  `docs/qa.md` (o, en Fase 0, dejarla anotada en `docs/00-origen.md`) y detenerse —
  nunca asumir y seguir.
- Tests y validación manual son condición de cierre de cada historia, no un
  "nice to have" posterior.
- Ningún commit rompe el build ni los tests existentes.
- Seguridad y manejo de secretos no se posponen a "después" — se auditan por
  historia (Fase 4), ajustado a lo que el proyecto realmente expone (ver
  glosario-plantilla, tabla de aplicabilidad).
- La responsabilidad final del PR, arquitectura y seguridad es humana.
- Idioma de los artefactos: **español** (`docs/`, commits, nombres de archivo),
  salvo identificadores de código, que siguen la convención del lenguaje/stack.

## Verificación humana entre fases

`docs/checklist-verificacion.md` es un control para la persona, no para el agente.
Antes de proponer avanzar a la fase siguiente o a la historia siguiente, el agente
le recuerda a la persona que revise la sección correspondiente y facilita la
verificación mostrando evidencia concreta (por ejemplo, el diff exacto o los
resultados de los comandos ejecutados). El agente no marca esa checklist por la
persona ni presenta sus propias afirmaciones como evidencia de que se completó.

---

## 1. Ideación y captura (antes de la Definición formal)

Esta fase existe porque las ideas no siempre nacen ya formadas — crecen mientras se
describen. El objetivo acá no es cerrar nada, es **no perder nada** de lo que va
surgiendo, en las palabras originales de quien lo imagina.

- [ ] `docs/00-origen.md`: bitácora viva de la idea, narrada en prosa con las
  frases textuales de quien propone el proyecto — **nunca parafraseadas por el
  agente**. Se actualiza por *append*, no se reescribe ni se resume en el camino.
- [ ] `docs/glosario-proyecto.md`: términos de dominio que la persona no maneja
  todavía (no son términos de ingeniería — son del tema del proyecto: música,
  finanzas, logística, lo que sea). Se completa en vivo, apenas aparece un
  término nuevo durante la conversación de ideación.
- [ ] Regla dura: en esta fase el agente **solo pregunta y documenta**. Nunca
  genera código, nunca arma un artefacto de producto, aunque la idea "suene
  lista" — ni siquiera si la persona lo pide de forma ambigua ("hazme algo tipo
  X"). Si hay intención real de construir algo ahora mismo, eso se confirma
  explícitamente antes de salir de esta fase.
- [ ] Checkpoint de fidelidad: a pedido, o cada vez que la conversación acumule
  varias ideas nuevas, el agente repasa TODA la conversación de ideación y
  responde explícitamente: *"¿qué recomendación, matiz o detalle técnico que
  mencioné se quedó en la charla y no llegó a ningún documento?"* — antes de
  pasar a la Fase 2.
- [ ] Cierre de fase: recién cuando la persona dice explícitamente algo como
  "esto ya está maduro", se congela `00-origen.md` (deja de editarse) y se
  deriva `docs/spec.md` a partir de él — nunca al revés. El origen es la fuente;
  la spec es la destilación.

---

## 2. Definición y revisión cruzada

- [ ] `docs/spec.md`: problema, usuario, objetivo, dentro/fuera de alcance —
  derivado de `00-origen.md`, citando de vuelta las frases que justifican cada
  decisión de alcance.
- [ ] Revisión cruzada (modelo/contexto limpio) → `docs/qa.md` (preguntas
  abiertas; NO reescribir la spec en bucle).
- [ ] `docs/stories.md`: historias pequeñas con criterios verificables +
  especificaciones integradas.
- [ ] `docs/stack.md`: stack cerrado y confirmado explícitamente, con su ADR
  correspondiente en `docs/decisiones.md` (el "por qué", no solo el "qué").

---

## 3. Patrones y reglas persistentes (condicional, no copiar por defecto)

Antes de marcar cualquier ítem de esta sección, completar la **tabla de
aplicabilidad** al principio de `docs/glosario-plantilla.md`: qué tipo de
superficie tiene el proyecto (¿UI componible? ¿red expuesta? ¿datos sensibles?
¿es backend-only? ¿es un script/CLI?). Un patrón que no aplica no se fuerza "por
si acaso" — se omite explícitamente y se anota por qué en `docs/decisiones.md`.

- [ ] Backend: fijar UN patrón de arquitectura acorde al tipo de proyecto (capas,
  hexagonal, event-driven, etc. — ver glosario-plantilla para cuándo usar cada
  uno) y nombres de helpers.
- [ ] Frontend (solo si el proyecto tiene UI componible): fijar organización de
  UI (ej. Atomic Design es un ejemplo, no una obligación universal).
- [ ] Guardar estas reglas + 2-3 archivos ejemplo ("patrones para copiar") en
  `AGENTS.md` (y archivo específico del harness si aplica, ej. `CLAUDE.md`).
- [ ] Seguridad: definir qué auditoría corresponde según la superficie real
  (OWASP Top 10 completo solo si hay red expuesta; si no, enfocar en manejo de
  archivos/permisos/secretos locales — ver glosario-plantilla).

---

## 4. Walking Skeleton (antes de la Historia 1)

- [ ] Levantar el recorrido extremo a extremo mínimo, **sin lógica de negocio
  real** (eso es lo que lo distingue de un MVP — ver glosario-plantilla).
- [ ] Verificar dependencias, rutas y un único comando de arranque (ej.
  `npm run dev` / `concurrently`).
- [ ] Probar en vivo, `git init` + primer commit.
- [ ] Configurar linter/formateador y confirmar que corre sin choque con el
  tooling.

---

## 5. Ciclo por historia (repetir)

- [ ] Abrir contexto limpio o *resume* acotado apuntando a `AGENTS.md` + historia
  activa.
- [ ] Implementar + tests (camino feliz, errores, bordes).
- [ ] Refactor temprano (mover responsabilidades, extraer átomos/middlewares,
  eliminar *slop*).
- [ ] Revisar `diff` + ejecutar subagente de auditoría **en modo solo lectura**
  (alcance de la auditoría definido en Fase 3, no genérico).
- [ ] Commit atómico.
- [ ] Cierre de ciclo (aprender): anotar fallos o sorpresas en
  `docs/decisiones.md` y actualizar `AGENTS.md` / `glosario-plantilla.md` si es
  una regla permanente — especialmente si un término de la plantilla se
  interpretó de forma distinta a la esperada (eso dispara una entrada nueva o
  ajustada en el glosario).

---

## 6. Cierre de proyecto / handoff

- [ ] `docs/decisiones.md` refleja el estado final de cada decisión relevante
  (no solo las del inicio).
- [ ] `docs/00-origen.md` y `docs/spec.md` siguen siendo coherentes entre sí
  (si divergieron durante el desarrollo, se anota por qué).
- [ ] Documentar en el `README.md` del proyecto cómo levantar el entorno desde
  cero, para que un humano nuevo (no otro agente) pueda retomarlo sin arqueología.
