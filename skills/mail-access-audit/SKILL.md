---
name: mail-access-audit
description: Auditar permisos y operaciones reales.
---

# mail-access-audit

## Procedimiento
Usa audit_query y access_list; revisa actor autenticado, cuenta, operación, resultado, marca temporal y política aplicada. Distingue solicitud, permiso concedido y ejecución efectiva. No borres logs ni expongas cuerpos de correo. Reporta desviaciones y verifica corrección, sin afirmar acciones no ejecutadas.

## Reglas de ejecución
Estas instrucciones no conceden permisos ni crean herramientas. Utiliza exclusivamente herramientas administrativas autenticadas del sistema. Si una capacidad no existe, informa la limitación y no simules éxito. Nunca incluyas secretos en resultados. Reporta estado comprobado, evidencia mínima y acción siguiente.
