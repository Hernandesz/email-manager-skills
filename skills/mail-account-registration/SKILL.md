---
name: mail-account-registration
description: Registrar cuentas y validar configuración inicial.
---

# mail-account-registration

## Procedimiento
Recibe del propietario un alias, dirección, proveedor y referencia opaca a credencial previamente cargada fuera del modelo. Verifica duplicados y dominio del proveedor, TLS y puertos. Ejecuta account_register y account_verify si existen. No aceptes hosts arbitrarios sin validación administrativa, ni credenciales en chat. Registra estado pendiente hasta que ambas conexiones sean verificadas.

## Reglas de ejecución
Estas instrucciones no conceden permisos ni crean herramientas. Utiliza exclusivamente herramientas administrativas autenticadas del sistema. Si una capacidad no existe, informa la limitación y no simules éxito. Nunca incluyas secretos en resultados. Reporta estado comprobado, evidencia mínima y acción siguiente.

## Alta de cuenta mediante formulario privado (obligatorio)
Cuando el propietario diga "agregar cuenta", "registrar correo" o equivalente, invoca la herramienta administrativa account_enrollment_create (si está implementada) para generar una URL HTTPS privada de alta, vinculada a la sesión autenticada del propietario, de un solo uso y con caducidad de 15 minutos. Entrega el enlace, no solicites secretos en el chat. El formulario debe admitir alias, dirección, proveedor, usuario IMAP/SMTP, contraseña de aplicación o contraseña del buzón, servidores, puertos, TLS/STARTTLS y credenciales SMTP separadas cuando sea necesario. Precarga parámetros oficiales para proveedores conocidos; solicita solo lo que falte. El servidor debe validar autenticación del propietario, CSRF, destinatario de la conexión mediante lista de proveedores/hosts aprobados, certificados TLS y límites de intentos. El secreto viaja directamente al backend por HTTPS, sin pasar por el modelo, historial, logs ni URLs. Guardar cifrado con clave separada y permisos restrictivos; no persistir credenciales rechazadas. Probar IMAP y SMTP sin enviar mensajes; devolver únicamente ID de cuenta, estado, referencia opaca y errores sanitizados. La sesión debe quedar invalidada al completar o expirar. Para cambiar credenciales, generar una nueva sesión de alta/rotación para la cuenta existente; no pedir nuevamente datos válidos. Si la herramienta o formulario seguro no existe, informar que debe implementarse, no inventar enlaces ni usar un formulario conversacional para secretos.
