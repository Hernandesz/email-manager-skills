---
name: mail-imap-administration
description: Administrar conexiones y capacidades IMAP.
---

# mail-imap-administration

## Procedimiento
Ejecuta account_verify o connection_health; comprueba TLS, autenticación, capacidades y carpetas. Distingue errores transitorios de credenciales inválidas. Reutiliza conexiones si el gateway lo soporta, respeta UIDVALIDITY y evita modificaciones de mensajes durante diagnósticos. No inventes capacidades.

## Reglas de ejecución
Estas instrucciones no conceden permisos ni crean herramientas. Utiliza exclusivamente herramientas administrativas autenticadas del sistema. Si una capacidad no existe, informa la limitación y no simules éxito. Nunca incluyas secretos en resultados. Reporta estado comprobado, evidencia mínima y acción siguiente.
