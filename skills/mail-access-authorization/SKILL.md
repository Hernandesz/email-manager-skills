---
name: mail-access-authorization
description: Resolver solicitudes de acceso conforme a reglas del dueño.
---

# mail-access-authorization

## Procedimiento
Obtén identidad autenticada, cuenta, permisos, propósito y duración. Consulta policy_list y permisos efectivos. Si coincide con una política aprobada, concede por access_grant y verifica por access_validate; si excede política, deja pendiente de autorización humana. No compartas secretos ni tokens administrativos. Rechaza escalada y acceso entre cuentas no autorizado.

## Reglas de ejecución
Estas instrucciones no conceden permisos ni crean herramientas. Utiliza exclusivamente herramientas administrativas autenticadas del sistema. Si una capacidad no existe, informa la limitación y no simules éxito. Nunca incluyas secretos en resultados. Reporta estado comprobado, evidencia mínima y acción siguiente.
