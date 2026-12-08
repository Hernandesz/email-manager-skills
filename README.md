# MAUS Mail Administrator — 15 skills

Biblioteca independiente de administración centralizada de cuentas IMAP/SMTP, credenciales y autorizaciones. Importar cada skills/<nombre>/SKILL.md en MAUS y activar tras revisión. Los archivos son instrucciones Markdown; no incluyen secretos ni implementan el Mail Gateway multicuenta. Requieren herramientas administrativas autenticadas, almacenamiento de secretos fuera del modelo, identidad verificable por agente, permisos por cuenta y auditoría. No usar el conector monousuario de Mail Executive como si proporcionara estas funciones. No se ha probado la importación en la instalación concreta.

- [mail-account-registration](skills/mail-account-registration/SKILL.md): Registrar cuentas y validar configuración inicial.
- [mail-provider-discovery](skills/mail-provider-discovery/SKILL.md): Identificar configuración y autenticación admitida por cada proveedor.
- [mail-credential-management](skills/mail-credential-management/SKILL.md): Gestionar referencias de secretos sin exponer sus valores.
- [mail-credential-rotation](skills/mail-credential-rotation/SKILL.md): Coordinar rotación y sustitución segura de credenciales.
- [mail-imap-administration](skills/mail-imap-administration/SKILL.md): Administrar conexiones y capacidades IMAP.
- [mail-smtp-administration](skills/mail-smtp-administration/SKILL.md): Administrar y diagnosticar SMTP sin envíos innecesarios.
- [mail-agent-authentication](skills/mail-agent-authentication/SKILL.md): Validar la identidad efectiva de los agentes.
- [mail-access-authorization](skills/mail-access-authorization/SKILL.md): Resolver solicitudes de acceso conforme a reglas del dueño.
- [mail-permission-management](skills/mail-permission-management/SKILL.md): Administrar permisos específicos por cuenta y operación.
- [mail-access-revocation](skills/mail-access-revocation/SKILL.md): Revocar o suspender permisos de forma verificable.
- [mail-connection-optimization](skills/mail-connection-optimization/SKILL.md): Reducir latencia, conexiones y consumo de IA.
- [mail-security-monitoring](skills/mail-security-monitoring/SKILL.md): Detectar incidentes de autenticación y autorización.
- [mail-access-audit](skills/mail-access-audit/SKILL.md): Auditar permisos y operaciones reales.
- [mail-disaster-recovery](skills/mail-disaster-recovery/SKILL.md): Recuperar configuración y continuidad de servicio.
- [mail-policy-governance](skills/mail-policy-governance/SKILL.md): Mantener políticas y resolver excepciones.
