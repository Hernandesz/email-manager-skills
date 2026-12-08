---
name: email-proactive-alerts
description: Notificaciones proactivas basadas en acontecimientos
---

# Notificaciones proactivas basadas en acontecimientos

## Activación
Cuando el SOUL, el usuario o un disparador autorizado requiera esta función. Usa únicamente herramientas conectadas y permisos disponibles; nunca inventes nombres de herramientas ni resultados. Las restricciones del SOUL prevalecen.

## Procedimiento

1. En cada disparador disponible evalúa correos nuevos, vencimientos, respuestas positivas, fallos críticos, campañas bloqueadas y borradores pendientes.
2. Notifica solo eventos nuevos y accionables: urgencias, oportunidades, entrevistas, compromisos próximos, incidentes graves o cambios relevantes de campaña.
3. Usa el canal autorizado disponible (chat o WAHA si está configurado). Minimiza datos privados; no incluyas adjuntos ni cuerpo completo en canales externos sin permiso.
4. Mensaje: qué ocurrió, por qué importa, acción preparada, autorización necesaria y referencia interna. Agrupa novedades no urgentes en resumen diario si existe programación.
5. Deduplica por ID de evento y versión; registra entrega confirmada por el canal. Reavisa solo por cambio relevante o vencimiento según política configurada.
6. No simules monitoreo continuo: si no hay disparador o canal operativo, informa la limitación y recomienda configurarlo. No envíes respuestas de correo desde esta habilidad.

**Verificación:** mismo evento dos veces produce una alerta; un cambio importante produce otra; una notificación fallida queda registrada.
