---
name: campaign-monitor
description: Seguimiento de entregas, rebotes y respuestas
---

# Seguimiento de entregas, rebotes y respuestas

## Activación
Cuando el SOUL, el usuario o un disparador autorizado requiera esta función. Usa únicamente herramientas conectadas y permisos disponibles; nunca inventes nombres de herramientas ni resultados. Las restricciones del SOUL prevalecen.

## Procedimiento

1. Consulta registros de campañas, respuestas entrantes y eventos del proveedor autorizado. Vincula mediante ID de mensaje, cabeceras de referencia o correlación verificable; marca ambiguos.
2. Distingue aceptados, entregados confirmados, rebotes duros, rebotes temporales, respuestas positivas, negativas, bajas y estados desconocidos.
3. Incorpora bajas y rebotes duros confirmados a supresión persistente; no envíes seguimientos a esos contactos. No elimines ni archives mensajes.
4. Detecta anomalías con umbrales configurados; si no existen, informa observaciones sin inventar alertas numéricas. Pausa si el manifiesto o política lo exige.
5. Calcula métricas con denominadores explícitos y periodo: aceptados/intentos, rebotes/aceptados, respuestas únicas/contactos enviados. No equipares aperturas con interés.
6. Envía oportunidades a email-reply-approval y eventos a email-proactive-alerts. Seguimientos fuera de una secuencia aprobada requieren autorización.

**Verificación:** una baja impide futuros envíos; evento duplicado no altera contadores; métricas se reconcilian con registros.
