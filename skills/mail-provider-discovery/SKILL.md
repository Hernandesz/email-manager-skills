---
name: mail-provider-discovery
description: Identificar configuración y autenticación admitida por cada proveedor.
---

# mail-provider-discovery

## Procedimiento
Consulta documentación oficial y configuración autorizada; distingue IMAP TLS 993, SMTP TLS 465 y STARTTLS 587 según proveedor. Comprueba si exige OAuth o contraseña de aplicación. No desactives validación TLS ni pruebes credenciales contra hosts desconocidos. Guarda solo configuración verificada y fecha.

## Reglas de ejecución
Estas instrucciones no conceden permisos ni crean herramientas. Utiliza exclusivamente herramientas administrativas autenticadas del sistema. Si una capacidad no existe, informa la limitación y no simules éxito. Nunca incluyas secretos en resultados. Reporta estado comprobado, evidencia mínima y acción siguiente.
