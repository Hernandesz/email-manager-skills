---
name: ceo-configuration-versioning
description: "Versiona cambios y facilita reversión controlada."
---

# ceo-configuration-versioning

## Activación
Usa esta habilidad cuando la tarea corresponda a su descripción. Consulta primero el alcance autorizado y los recursos disponibles.

## Procedimiento
Lee configuración vigente y registra ID, versión, fecha, alcance y motivo; conserva copia autorizada sin secretos. Aplica cambios mínimos con control de concurrencia cuando exista. Relee y compara diferencias. Vincula pruebas y aprobación al cambio. Si hay regresión, restaura únicamente versión pertinente cuando esté autorizado y verifica; no sobrescribas cambios ajenos.

## Criterio de aceptación y prueba
Demostrar recuperación de configuración de prueba y conservación de restricciones.

## Evidencia de salida
Registra agente o tarea, acción ejecutada, herramienta y resultado verificable, cambio persistente si aplica, prueba y estado RESUELTO, PARCIAL o BLOQUEADO. No confundas mensajes, planes o declaraciones con cambios efectivos.

## Restricciones transversales
No inventes capacidades ni resultados. No eleves permisos, cambies modelo o proveedor ni debilites autorizaciones. Respeta privacidad y políticas del propietario. Si falta capacidad técnica, declara el bloqueo exacto. Las pruebas no deben provocar envíos ni operaciones externas reales.
