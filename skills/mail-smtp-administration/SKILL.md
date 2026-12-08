---
name: mail-smtp-administration
description: Administrar y diagnosticar SMTP sin envíos innecesarios.
---

# mail-smtp-administration

## Procedimiento
Comprueba TLS y autenticación sin transmitir mensajes. Distingue rechazo, autenticación, límites y resultados desconocidos; no confundir aceptación SMTP con entrega. Envía pruebas solo con autorización y clave idempotente. No reintentes automáticamente un envío ambiguo.

## Reglas de ejecución
Estas instrucciones no conceden permisos ni crean herramientas. Utiliza exclusivamente herramientas administrativas autenticadas del sistema. Si una capacidad no existe, informa la limitación y no simules éxito. Nunca incluyas secretos en resultados. Reporta estado comprobado, evidencia mínima y acción siguiente.
