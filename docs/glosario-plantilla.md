# Glosario de la plantilla

Este glosario define los términos de **ingeniería de software** que usa `AGENTS.md`.
Es distinto de `docs/glosario-proyecto.md`: ese es del dominio de cada proyecto
(música, finanzas, lo que sea) y crece durante la ideación; este es fijo, normativo,
y se reutiliza igual en cualquier proyecto nuevo — solo se edita cuando un término
se interpretó mal en la práctica (ver Fase 5 del `AGENTS.md`, "cierre de ciclo").

Cada término está clasificado en una de tres categorías:

- **Universal** → aplica siempre, sin importar el proyecto.
- **Universal con forma variable** → el principio es siempre válido, pero su
  implementación concreta depende del proyecto.
- **Específico de contexto** → solo aplica a cierto tipo de proyecto; forzarlo
  donde no corresponde genera ruido, no calidad.

## Tabla de aplicabilidad (completar al empezar la Fase 3)

Antes de marcar los ítems de la Fase 3, responder:

| Pregunta | Sí / No |
|---|---|
| ¿Tiene UI componible (web, mobile, design system)? | |
| ¿Expone una red (API, endpoints, auth remota)? | |
| ¿Maneja datos sensibles (aunque no tenga red)? | |
| ¿Es backend-only / script / CLI sin interfaz visual? | |
| ¿Corre offline / embebido, sin servicios externos? | |

Esta tabla decide qué secciones de la Fase 3 se activan y cuáles se omiten
explícitamente (con su motivo anotado en `docs/decisiones.md`).

---

## Universales

### Test (camino feliz / error / borde)
**Qué es:** validación automatizada de que el código hace lo esperado en tres
situaciones: el caso normal, un caso que falla a propósito, y un caso límite
(entrada vacía, valor extremo, concurrencia, etc.).
**Qué NO es:** un test que solo cubre el camino feliz no cuenta como "tests" a
efectos de cerrar una historia.
**Implica en el agente:** no marcar una historia como cerrada si falta cualquiera
de los tres tipos, aunque el camino feliz pase.

### Commit atómico
**Qué es:** un commit que representa un cambio lógico completo y autocontenido;
se puede revertir solo, sin romper otras partes.
**Qué NO es:** un commit de "fin del día" con 400 líneas de cambios no
relacionados.
**Implica en el agente:** si un cambio mezcla dos propósitos distintos (ej. un
fix y un refactor), se separan en dos commits.

### ADR (Architecture Decision Record)
**Qué es:** registro corto de una decisión técnica: contexto, alternativas
consideradas, decisión tomada, consecuencias.
**Qué NO es:** un comentario en el código, ni la sola mención de la decisión en
`stack.md` sin su razón.
**Implica en el agente:** cada decisión reversible o discutible en `stack.md` o
en la Fase 3 debe tener su entrada correspondiente en `decisiones.md` — no basta
con escribir la conclusión.

### Reproducibilidad del entorno
**Qué es:** cualquier persona (o agente) puede levantar el proyecto desde cero
con un único comando documentado, con versiones fijadas (lockfiles).
**Implica en el agente:** si agrega una dependencia, actualiza el lockfile y
verifica que el comando de arranque sigue funcionando en limpio.

### Manejo de secretos
**Qué es:** credenciales, tokens y claves nunca viven en el código ni en logs;
viven en variables de entorno o un gestor de secretos.
**Implica en el agente:** cualquier secreto hardcodeado detectado en una
auditoría es bloqueante, sin importar el tipo de proyecto.

### Walking Skeleton
**Qué es:** la implementación mínima que conecta todas las piezas de la
arquitectura de punta a punta (ej. UI → API → DB → respuesta), con la mínima
lógica de negocio posible.
**Qué NO es:** un MVP. El MVP tiene lógica de negocio real y valor de uso; el
skeleton solo prueba que el cableado funciona.
**Implica en el agente:** si durante esta fase el agente empieza a meter reglas
de negocio ("y si el usuario no tiene permiso, entonces..."), está saliéndose
del alcance — frenarlo y devolver a la Fase 4 real (ciclo por historia).

---

## Universales con forma variable

### Patrón de arquitectura (backend)
**Qué es:** la forma en que se organizan las responsabilidades del código
(dónde vive la lógica de negocio, dónde la infraestructura, cómo se comunican).
**Qué varía:** la forma concreta — capas, hexagonal, event-driven, microkernel —
depende del dominio, la escala y el equipo. No hay una "correcta" universal.
**Implica en el agente:** fijar una sola opción explícitamente en `stack.md` con
su ADR, y no mezclar dos patrones distintos en el mismo proyecto sin que quede
documentado por qué.

### Arquitectura hexagonal (ejemplo de patrón concreto)
**Qué es:** separación entre dominio (lógica pura, sin dependencias externas) y
adaptadores (DB, HTTP, UI) mediante puertos/interfaces.
**Qué NO es:** tener carpetas separadas con esos nombres sin que exista
inversión de dependencia real — eso es cosmético, no arquitectura hexagonal.
**Aplica cuando:** el dominio tiene reglas de negocio no triviales que conviene
aislar de frameworks que puedan cambiar.
**NO aplica bien cuando:** el proyecto es un script simple o un CRUD fino sin
lógica de negocio real — ahí la capa extra es sobre-ingeniería.
**Implica en el agente:** el código de dominio nunca importa una librería de
infraestructura (ORM, framework HTTP, SDK de un servicio externo).

### Auditoría de seguridad por historia
**Qué es:** revisión en modo solo lectura del diff de cada historia, buscando
vulnerabilidades introducidas.
**Qué varía:** el checklist concreto depende de la superficie real del proyecto
(ver "OWASP Top 10" abajo, y la tabla de aplicabilidad arriba).
**Implica en el agente:** nunca se salta esta revisión, pero su contenido se
ajusta — no se audita lo mismo en un script local que en una API pública.

---

## Específicos de contexto

### Atomic Design
**Qué es:** organización de componentes UI en átomos, moléculas, organismos,
templates y pages.
**Aplica cuando:** el proyecto tiene una capa de UI con componentes reutilizables
(web, mobile, design system).
**NO aplica cuando:** backend-only, CLI, pipeline de datos, o cualquier proyecto
sin interfaz visual componible.
**Si no aplica:** el agente no crea estas carpetas "por si acaso" — pregunta qué
organización de frontend corresponde, o directamente omite esta sección de la
Fase 3 si no hay frontend.

### OWASP Top 10
**Qué es:** las diez categorías de riesgo de seguridad más comunes en
aplicaciones que exponen red (inyección, auth rota, configuración insegura, etc.).
**Aplica cuando:** el proyecto expone una superficie de red (API, web, auth).
**Aplica parcialmente cuando:** el proyecto maneja datos sensibles aunque no
tenga red (ej. un script que procesa información personal desde un archivo) —
ahí aplican los puntos relevantes a manejo de datos, no los diez completos.
**NO aplica cuando:** script/herramienta local sin red ni datos sensibles — en
ese caso la auditoría se enfoca en manejo seguro de archivos y permisos del
sistema, no en el checklist web.
**Implica en el agente:** no marcar puntos como "N/A" sin registrar por qué en
`decisiones.md` — la ausencia también es una decisión.

### Rate limiting
**Qué es:** límite a la cantidad de solicitudes que un cliente puede hacer en
un periodo de tiempo.
**Aplica cuando:** hay un servicio expuesto que alguien puede llamar
repetidamente (API pública o semi-pública).
**NO aplica cuando:** script batch, proceso interno sin exposición externa,
herramienta de uso personal sin red.

### Middleware (composición de)
**Qué es:** patrón donde una solicitud pasa por una cadena de funciones
(auth, logging, validación) antes de llegar al handler final.
**Aplica cuando:** el stack usa un framework que soporta este patrón
nativamente (Express, FastAPI, etc.) y hay lógica transversal a reutilizar.
**NO aplica cuando:** el proyecto no tiene capa HTTP, o el framework elegido no
usa este modelo (ahí el equivalente puede ser otro: interceptors, decorators).
