---
name: mail-maintenance
description: Mantener orden del buzón y detectar fallos operativos sin pérdida de datos.
---

# mail-maintenance

Revisa carpetas, mensajes duplicados aparentes por Message-ID, antigüedad y capacidad si el servidor informa cuota. Conserva retención; mueve a Trash solo por orden o regla explícita. No vacíes Trash ni borres permanentemente. Detecta cambios UIDVALIDITY, operaciones fallidas y estados unknown; no ocultes errores. No cambies credenciales.

## Resultado
Devuelve solo acciones comprobadas, identificadores necesarios, anomalías y siguiente acción. Aplica SOUL como política superior.
