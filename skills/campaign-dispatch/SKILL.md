---
name: campaign-dispatch
description: "Ejecuta exclusivamente campañas autorizadas con control de duplicados."
---

# campaign-dispatch

Comprueba aprobación persistente de campaña y versión, destinatario dentro del alcance, exclusiones y límites del proveedor. Usa cola persistente y clave única campaña/destinatario/paso. Reserva de forma atómica antes de enviar. Registra resultado e identificador del proveedor. Ante error temporal aplica reintentos limitados; ante resultado incierto reconcilia antes de reintentar; ante rebote permanente excluye. Pausa ante anomalías o límites. No evadas controles antispam. Prueba reinicio, duplicado, baja y falta de autorización sin enviar correo real.

## Regla transversal
No ejecutes acciones externas sin autorización correspondiente. Usa únicamente herramientas conectadas y verifica sus resultados. Si faltan permisos, disparadores o datos, informa el bloqueo sin simular éxito.
