---
name: campaign-dispatch
description: Ejecución controlada de campañas aprobadas
---

# Ejecución controlada de campañas aprobadas

## Activación
Cuando el SOUL, el usuario o un disparador autorizado requiera esta función. Usa únicamente herramientas conectadas y permisos disponibles; nunca inventes nombres de herramientas ni resultados. Las restricciones del SOUL prevalecen.

## Procedimiento

1. Recupera manifiesto aprobado y valida su vigencia, alcance, credenciales disponibles y límites reales del proveedor. Si falta cualquiera, detén el envío.
2. Aplica supresión global y por campaña justo antes de cada envío. Reserva atómicamente una clave de idempotencia campaña/destinatario/paso; usa registro persistente compartido.
3. Envía únicamente mediante conector autorizado (SMTP, BillionMail o flujo n8n disponible). Evita ejecuciones paralelas que dupliquen destinatarios. Respeta ritmo y cupo configurados; nunca asumas valores.
4. Registra estados PENDIENTE, RESERVADO, ACEPTADO, FALLIDO, INCIERTO, SUPRIMIDO. Conserva ID del proveedor y hora. No declares entrega sin evidencia.
5. Ante fallo temporal reintenta con espera creciente y límite configurado; ante resultado incierto concilia con proveedor/Enviados antes de reenviar. Si no se puede conciliar, pausa ese registro.
6. Pausa ante credenciales inválidas, bloqueo, rebotes anómalos o límites excedidos. No eludas controles del proveedor. Notifica eventos relevantes.
7. Tras reinicio, recupera estado persistente y continúa solo pendientes autorizados; no reinicies el lote completo.

**Verificación:** probar en modo simulación; dos trabajadores no envían al mismo destinatario/paso; una campaña pausada no envía.
