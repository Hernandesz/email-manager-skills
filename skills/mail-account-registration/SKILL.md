---
name: mail-account-registration
description: Registrar cuentas y validar configuración inicial.
---

# mail-account-registration

## Procedimiento
Recibe del propietario un alias, dirección, proveedor y referencia opaca a credencial previamente cargada fuera del modelo. Verifica duplicados y dominio del proveedor, TLS y puertos. Ejecuta account_register y account_verify si existen. No aceptes hosts arbitrarios sin validación administrativa, ni credenciales en chat. Registra estado pendiente hasta que ambas conexiones sean verificadas.

## Reglas de ejecución
Estas instrucciones no conceden permisos ni crean herramientas. Utiliza exclusivamente herramientas administrativas autenticadas del sistema. Si una capacidad no existe, informa la limitación y no simules éxito. Nunca incluyas secretos en resultados. Reporta estado comprobado, evidencia mínima y acción siguiente.
