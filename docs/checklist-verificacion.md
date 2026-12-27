# Checklist de verificación

> No es una checklist que completa el agente — es la que completás **vos**,
> revisando evidencia concreta, antes de decirle "seguí" a la fase siguiente
> o a la próxima historia. "Ya lo hice" de un agente no es evidencia; un
> diff, un archivo abierto, o un comando corrido por vos, sí lo es.
>
> Aplica en dos niveles: se repite en cada fase de `AGENTS.md` dentro de un
> mismo proyecto, y es genérica entre proyectos — no tiene nada específico de
> ninguno en particular, por eso vive acá y no en un repo puntual.

## Regla general, antes de cualquier checklist puntual

Para cualquier paso, el chequeo más confiable no es preguntar "¿lo hiciste?"
sino pedir evidencia:

> Mostrame el diff exacto de lo que cambiaste en este paso.

Un agente puede afirmar que cumplió algo sin haberlo hecho realmente, o
haberlo hecho a medias. Un diff no miente.

---

## Fase 1 — Ideación y captura

- [ ] Abriste `docs/00-origen.md` vos mismo (`type docs\00-origen.md` en
      Windows) — no confiaste en que el agente diga "ya quedó guardado".
- [ ] Las frases entre comillas son literalmente tuyas, palabra por palabra
      — las comparaste contra lo que vos escribiste.
- [ ] El agente no mezcló sus propias interpretaciones con tus citas sin
      dejarlo explícitamente separado.
- [ ] `docs/glosario-proyecto.md` tiene contenido real, no quedó vacío.
- [ ] Corriste `git diff` antes del commit, para ver línea por línea qué
      cambió — no asumiste que "reemplazó el archivo" significa lo que
      vos pediste.

## Fase 2 — Definición y revisión cruzada

- [ ] Cada punto de "dentro/fuera de alcance" en `docs/spec.md` se puede
      rastrear a una frase concreta de `docs/00-origen.md` (la sección de
      trazabilidad no está vacía ni es genérica).
- [ ] No hay nada en "dentro de alcance" que vos nunca dijiste — revisaste
      si el agente completó con supuestos propios "razonables".
- [ ] Las preguntas de `docs/qa.md` son preguntas de verdad abiertas, no una
      reescritura de la spec disfrazada de preguntas.
- [ ] Cada elección en `docs/stack.md` tiene su ADR correspondiente en
      `docs/decisiones.md`, con el "por qué" y no solo la conclusión.

## Fase 3 — Patrones y reglas persistentes

- [ ] La tabla de aplicabilidad de `docs/glosario-plantilla.md` (UI, red
      expuesta, datos sensibles, etc.) está completa ANTES de que se haya
      fijado cualquier patrón de arquitectura — no se eligió "hexagonal"
      o similar por defecto, sin pasar por la tabla.
- [ ] La escala del proyecto (chico/mediano/grande, ver sección al inicio
      de `AGENTS.md`) está declarada en `docs/stack.md`, y lo que se exige
      en esta fase corresponde a esa escala — no se está aplicando ADR y
      auditoría con subagente a cada decisión mínima en un prototipo chico.
- [ ] **Todo patrón o concepto de arquitectura usado que no esté en
      `docs/glosario-plantilla.md`** (sea cual sea — no tiene por qué estar
      ya previsto) se definió ahí ANTES de aplicarse, con el mismo formato
      que las entradas existentes: qué es / qué NO es / cuándo aplica /
      cuándo no aplica / qué implica en el agente — y se clasificó en una
      de las tres categorías (universal / universal con forma variable /
      específico de contexto). Si el agente lo usó sin definirlo primero,
      se frena y se pide la definición antes de seguir.

## Fase 4 — Walking Skeleton

- [ ] Corre con un único comando documentado, tal cual dice la plantilla.
- [ ] Lo probaste vos mismo ejecutando el comando — no le preguntaste al
      agente si funciona.
- [ ] Revisaste el código generado: no tiene lógica de negocio real
      mezclada (si la tiene, se pasó de fase — ver glosario-plantilla,
      entrada "Walking Skeleton").

## Fase 5 — Ciclo por historia (se repite en cada historia)

- [ ] `git log` muestra un commit atómico — un solo propósito, no varias
      cosas mezcladas.
- [ ] Corriste los tests vos mismo (`npm test`, `pytest`, etc.) — no
      preguntaste "¿pasaron los tests?", los ejecutaste.
- [ ] Pediste explícitamente el resultado de la auditoría de seguridad —
      no diste por hecho que se corrió.
- [ ] Si se trabaja con PRs, el checklist de
      `.github/PULL_REQUEST_TEMPLATE.md` está completo, no solo tildado de
      apuro.
- [ ] Si algún término de la plantilla se interpretó distinto a lo
      esperado durante esta historia, quedó anotado en
      `docs/glosario-plantilla.md` antes de cerrar el ciclo.

## Fase 6 — Cierre de proyecto / handoff

- [ ] `docs/decisiones.md` refleja el estado final, no solo las decisiones
      del arranque.
- [ ] `docs/00-origen.md` y `docs/spec.md` siguen siendo coherentes entre
      sí — si divergieron durante el desarrollo, está anotado por qué.
- [ ] El `README.md` del proyecto permite levantar el entorno desde cero
      sin preguntarte nada — probalo como si fueras otra persona.
