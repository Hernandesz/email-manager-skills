---
name: mail-connection-optimization
description: Reducir latencia, conexiones y consumo de IA.
---

# mail-connection-optimization

## Procedimiento
Consulta métricas reales. Usa pooling aislado por cuenta, reconexión con backoff limitado, IMAP IDLE y sincronización incremental si disponibles. No mantengas conexiones reutilizables tras revocación de permisos sin revalidación. Aplica límites de concurrencia por proveedor. No hagas sondeos repetitivos ni inventes mejoras.

## Reglas de ejecución
Estas instrucciones no conceden permisos ni crean herramientas. Utiliza exclusivamente herramientas administrativas autenticadas del sistema. Si una capacidad no existe, informa la limitación y no simules éxito. Nunca incluyas secretos en resultados. Reporta estado comprobado, evidencia mínima y acción siguiente.
