---
name: mail-credential-management
description: Gestionar referencias de secretos sin exponer sus valores.
---

# mail-credential-management

## Procedimiento
Usa credential_status y la interfaz segura del sistema. Nunca recuperes valores de contraseñas ni los copies a prompts, logs, memoria, skills o mensajes entre agentes. Si falta un secreto, solicita al dueño que lo registre mediante interfaz privada. Verifica que la referencia pertenezca a la cuenta correcta y que funcione.

## Reglas de ejecución
Estas instrucciones no conceden permisos ni crean herramientas. Utiliza exclusivamente herramientas administrativas autenticadas del sistema. Si una capacidad no existe, informa la limitación y no simules éxito. Nunca incluyas secretos en resultados. Reporta estado comprobado, evidencia mínima y acción siguiente.

## Captura inicial y actualización
Utiliza exclusivamente el formulario privado de alta descrito en mail-account-registration. El modelo recibe estado y referencia opaca, nunca el secreto. No solicites contraseña por conversación ni permitas que otro agente complete o lea el formulario. La rotación usa una nueva sesión autenticada de un solo uso. Si no está implementado, reporta el bloqueo.
