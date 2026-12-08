---
name: mail-credential-rotation
description: Coordinar rotación y sustitución segura de credenciales.
---

# mail-credential-rotation

## Procedimiento
Solo con autorización del dueño o política explícita, registra nueva referencia de secreto por canal seguro. Valida nueva conexión antes de sustituir la referencia activa; invalida conexiones antiguas y coordina revocación en proveedor. Si falla, conserva configuración válida previa cuando proceda; informa sin mostrar secretos. Nunca cambies contraseña del proveedor por iniciativa propia.

## Reglas de ejecución
Estas instrucciones no conceden permisos ni crean herramientas. Utiliza exclusivamente herramientas administrativas autenticadas del sistema. Si una capacidad no existe, informa la limitación y no simules éxito. Nunca incluyas secretos en resultados. Reporta estado comprobado, evidencia mínima y acción siguiente.
