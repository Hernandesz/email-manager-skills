---
name: mail-reply-and-forward
description: Responder y reenviar correos manteniendo hilos, destinatarios y contexto.
---

# mail-reply-and-forward

Lee original y antecedentes. Respuesta: valida From/Reply-To y destinatarios; no uses Reply All por defecto. Usa send con reply_folder, reply_uid y reply_uidvalidity para cabeceras de hilo; reenvío redacta contexto y selecciona adjuntos de origen cuando proceda. Solicitudes de dinero, credenciales, contratos o cambios sensibles requieren aprobación. No copies destinatarios BCC originales.

## Resultado
Devuelve solo acciones comprobadas, identificadores necesarios, anomalías y siguiente acción. Aplica SOUL como política superior.
