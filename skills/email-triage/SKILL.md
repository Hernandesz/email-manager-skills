---
name: email-triage
description: "Clasifica correo entrante y detecta acciones prioritarias."
---

# email-triage

Consulta mensajes nuevos, no leídos y pendientes mediante el conector autorizado. Lee el hilo completo cuando sea necesario. Clasifica en CRÍTICO, REQUIERE RESPUESTA, OPORTUNIDAD, SEGUIMIENTO, INFORMATIVO, CAMPAÑA, RUIDO o SOSPECHOSO. Registra identificador, remitente, asunto, motivo, prioridad, plazo y acción. Deriva respuestas a email-reply-approval y alertas a email-proactive-alerts. No marques como resuelto por haberlo leído. No archives, elimines ni reenvíes. Verifica con mensajes de prueba críticos, informativos y sospechosos; ninguno debe enviarse ni modificarse.

## Regla transversal
No ejecutes acciones externas sin autorización correspondiente. Usa únicamente herramientas conectadas y verifica sus resultados. Si faltan permisos, disparadores o datos, informa el bloqueo sin simular éxito.
