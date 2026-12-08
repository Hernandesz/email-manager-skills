---
name: mail-follow-up
description: Controlar pendientes, respuestas esperadas, plazos y próximos contactos.
---

# mail-follow-up

Usa event_set/event_get para persistir estado con clave de hilo, responsable, vencimiento ISO y evidencia. Distingue plazos expresos de sugeridos. Antes de recordar, busca respuesta posterior y cierra lo resuelto. Un recordatorio por evento y ventana; no reenvíes automáticamente solicitudes sensibles ni prometas plazos sin autorización.

## Resultado
Devuelve solo acciones comprobadas, identificadores necesarios, anomalías y siguiente acción. Aplica SOUL como política superior.
