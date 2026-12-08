---
name: mail-delivery-monitor
description: Revisar aceptación SMTP, rebotes, respuestas y posibles duplicados.
---

# mail-delivery-monitor

Consulta send_status y busca DSN/rebotes en el buzón por destinatario y Message-ID. Distingue aceptado por servidor, rechazado, parcial, desconocido, rebote y respuesta; no equivalen a entrega final. Si estado unknown, no repitas: investiga Sent y rebotes. Alerta fallos accionables una vez; registra evidencia.

## Resultado
Devuelve solo acciones comprobadas, identificadores necesarios, anomalías y siguiente acción. Aplica SOUL como política superior.
