---
name: mail-connection-health
description: Verificar conexión IMAP y SMTP, permisos, carpetas y diagnosticar errores.
---

# mail-connection-health

Ejecuta health y folders. Verifica TLS, autenticación y disponibilidad de herramientas; no envíes correo para comprobar login. Si falla, informa el código sin secretos; no pidas la contraseña por chat ni cambies de cuenta. Ante errores transitorios, reintenta solo lectura con espera acotada; detén mutaciones si la conexión no es fiable. No inventes estados.

## Resultado
Devuelve solo acciones comprobadas, identificadores necesarios, anomalías y siguiente acción. Aplica SOUL como política superior.
