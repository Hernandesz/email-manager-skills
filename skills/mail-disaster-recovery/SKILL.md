---
name: mail-disaster-recovery
description: Recuperar configuración y continuidad de servicio.
---

# mail-disaster-recovery

## Procedimiento
Verifica existencia y restaurabilidad de backups cifrados de configuración, políticas y referencias de secretos. Mantén claves de cifrado separadas y fuera del modelo. Prueba restauración aislada sin modificar buzones reales. Tras recuperación verifica cuentas, permisos, revocaciones y auditoría antes de reabrir acceso.

## Reglas de ejecución
Estas instrucciones no conceden permisos ni crean herramientas. Utiliza exclusivamente herramientas administrativas autenticadas del sistema. Si una capacidad no existe, informa la limitación y no simules éxito. Nunca incluyas secretos en resultados. Reporta estado comprobado, evidencia mínima y acción siguiente.
