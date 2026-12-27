# Decisiones técnicas (ejemplo)

## 2026-01-10 — Notificación por WhatsApp (API de Twilio) en vez de app propia
**Contexto:** el usuario pidió explícitamente no abrir una app para esto.
**Alternativas consideradas:** app con push notifications; email diario; bot de Telegram.
**Decisión:** WhatsApp vía Twilio, por ser el canal que el usuario ya revisa a diario.
**Consecuencias:** dependencia de un servicio pago de terceros; límite de mensajes de la cuenta gratuita.
**Protege:** la frase del origen "no quiero abrir nada, que me llegue un mensaje nomás".
