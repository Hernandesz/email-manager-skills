---
name: mail-access-revocation
description: Revocar o suspender permisos de forma verificable.
---

# mail-access-revocation

## Procedimiento
Usa access_revoke ante orden del propietario, expiración o regla de seguridad aprobada. Invalida autorizaciones y sesiones pertinentes; verifica access_validate denegado para el principal afectado. No revocar permisos ajenos al alcance. Registra evidencia, hora y motivo. Si no existe revocación efectiva, reporta incidente.

## Reglas de ejecución
Estas instrucciones no conceden permisos ni crean herramientas. Utiliza exclusivamente herramientas administrativas autenticadas del sistema. Si una capacidad no existe, informa la limitación y no simules éxito. Nunca incluyas secretos en resultados. Reporta estado comprobado, evidencia mínima y acción siguiente.
