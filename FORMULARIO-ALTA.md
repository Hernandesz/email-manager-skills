# Formulario de alta de cuentas — MailAdmin

## Instrucción adicional para SOUL
Cuando el propietario solicite agregar o actualizar una cuenta, genera un formulario privado mediante una herramienta real de alta segura. Precarga los parámetros del proveedor, solicita solo los datos necesarios y entrega un enlace temporal autenticado. La contraseña debe enviarse directamente al backend de almacenamiento cifrado del Gateway por HTTPS, nunca al modelo ni al chat. Valida IMAP/SMTP, registra la cuenta con identificador único y confirma su estado. Si falta la capacidad de generar el formulario, reporta la limitación sin solicitar secretos por conversación. Los demás agentes reciben permisos operativos, no contraseñas.

## Campos
Alias, proveedor, dirección de correo, usuario IMAP, contraseña IMAP (enmascarada), host IMAP, puerto, cifrado; opción de reutilizar credencial para SMTP, usuario y contraseña SMTP si diferentes, host SMTP, puerto, cifrado; notas no secretas opcionales. Acciones: Probar conexión sin enviar / Guardar cuenta verificada / Cancelar. Para OAuth cuando el proveedor lo exija, usar flujo oficial, no contraseña en chat.

## Contrato propuesto (no implementado)
- account_enrollment_create: sesión de alta o rotación, autenticación del dueño, enlace HTTPS temporal de un solo uso con 15 min de caducidad. No devuelve secretos.
- account_enrollment_status: estado, account_id, resultado IMAP/SMTP, error sanitizado.
- Backend: autenticación de propietario, CSRF, caducidad, protección de sesión, allowlist de servidores de correo, TLS verificado, rate limits, no registro de secretos, cifrado autenticado en reposo y clave separada. No enviar contraseña al LLM.
- Guardar solo tras verificar ambas conexiones; cancelar no persiste secretos. La autorización de bots es posterior y por cuenta/operación.

Este documento es una especificación; no crea una aplicación web, almacenamiento de secretos ni endpoint operativo. Requiere implementar y desplegar el Mail Gateway multicuenta.
