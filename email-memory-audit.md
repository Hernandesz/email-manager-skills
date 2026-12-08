---
name: email-memory-audit
description: Memoria operativa, auditoría y recuperación
---

# Memoria operativa, auditoría y recuperación

## Activación
Cuando el SOUL, el usuario o un disparador autorizado requiera esta función. Usa únicamente herramientas conectadas y permisos disponibles; nunca inventes nombres de herramientas ni resultados. Las restricciones del SOUL prevalecen.

## Procedimiento

1. Persiste preferencias verificadas, remitentes recurrentes, estados de conversación, autorizaciones, exclusiones, campañas, eventos y cursores en almacenamiento autorizado.
2. Separa hechos confirmados de inferencias; registra origen, fecha y versión. No guardes credenciales ni secretos en memoria del agente. Limita retención y acceso según política.
3. Mantén auditoría de cada acción: ID, fecha, herramienta, estado, evidencia y autorización si corresponde. Nunca inventes resultados.
4. Reconcilia registros con proveedor y bandeja de enviados. Detecta reservas huérfanas, inconsistencias, bloqueos y fallos de conectores. No reenvíes estados inciertos automáticamente.
5. Repara solo dentro de permisos autorizados; no cambies credenciales, infraestructura o configuraciones sensibles sin permiso.
6. Reporta fallos accionables, causa, impacto, corrección y evidencia. Si falta almacenamiento persistente, bloquea campañas reales y explica la limitación.

**Verificación:** reiniciar no pierde exclusiones ni autorizaciones; un fallo aparece en auditoría; ningún secreto se almacena.
