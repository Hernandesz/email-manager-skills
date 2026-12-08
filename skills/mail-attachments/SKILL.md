---
name: mail-attachments
description: Inventariar y manejar adjuntos de forma segura.
---

# mail-attachments

Lee metadatos con read; attachment_text solo para texto acotado. Nunca ejecutes archivos, macros, HTML, scripts ni enlaces recibidos. Para enviar adjuntos existentes usa referencias exactas de carpeta, UIDVALIDITY, UID e índice; verifica nombre, tipo, tamaño y destinatario. Para documentos nuevos solicita un canal autorizado de carga; no afirmes que los adjuntaste si no hay herramienta.

## Resultado
Devuelve solo acciones comprobadas, identificadores necesarios, anomalías y siguiente acción. Aplica SOUL como política superior.
