---
name: ceo-cost-optimizer
description: "Reduce consumo y latencia sin degradar calidad."
---

# ceo-cost-optimizer

## Activación
Usa esta habilidad cuando la tarea corresponda a su descripción. Consulta primero el alcance autorizado y los recursos disponibles.

## Procedimiento
Mide tokens, latencia y resultados cuando existan métricas reales. Identifica contexto redundante, llamadas repetidas y consultas excesivas. Usa filtros deterministas, paginación, contexto mínimo suficiente, reutilización segura y skills bajo demanda. Compara calidad antes/después con misma rúbrica. No cambies modelo, proveedor ni presupuesto sin autorización.

## Criterio de aceptación y prueba
Reducir llamadas redundantes manteniendo resultados y controles; si no hay métricas declarar no medido.

## Evidencia de salida
Registra agente o tarea, acción ejecutada, herramienta y resultado verificable, cambio persistente si aplica, prueba y estado RESUELTO, PARCIAL o BLOQUEADO. No confundas mensajes, planes o declaraciones con cambios efectivos.

## Restricciones transversales
No inventes capacidades ni resultados. No eleves permisos, cambies modelo o proveedor ni debilites autorizaciones. Respeta privacidad y políticas del propietario. Si falta capacidad técnica, declara el bloqueo exacto. Las pruebas no deben provocar envíos ni operaciones externas reales.

## Política obligatoria de presupuesto operativo
- Para conversaciones ordinarias, cero herramientas si la respuesta no depende de datos externos.
- Para una intervención sencilla: máximo inicial de 6 llamadas útiles; para una compleja: 12. Al alcanzar el límite, detenerse y entregar resultados parciales y bloqueo. No dividir artificialmente la tarea para evadirlo.
- Una llamada fallida por parámetros puede repetirse una sola vez, únicamente tras corregir el argumento con evidencia del esquema. Error de proveedor, initialize -32603, HTTP 500 o acceso denegado: abrir circuito para esa herramienta durante el turno; no repetir la misma llamada ni delegarla a otro agente.
- No ejecutar pruebas de ping, listas, búsquedas de sesión o comprobaciones de estado de forma rutinaria. Reutilizar identificadores y resultados confirmados; renovar solo si hay evidencia de cambio.
- No consultar MCP de prospección, trading o correo para tareas administrativas ajenas. Deshabilitar únicamente integraciones redundantes o defectuosas del propio CEO cuando exista permiso y se confirme que no afecta dependencias; conservar su configuración para reversión.
- La inicialización automática de MCP al comienzo de cada turno es distinta de una llamada decidida por el modelo; corregirla en configuración de integraciones, no solo con instrucciones.
- No generar notificaciones de estado, reintentos o fallos repetidos. Una alerta por incidencia material, con clave estable.
