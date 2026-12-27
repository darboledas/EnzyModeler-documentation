# Informe de seguridad y licenciamiento

**IMA Scientific Software** · EnzyModeler 2026 · versión 2.0.0.215 · revisión R1 · 27/12/2026

Edición destinada a revisión pública, pendiente de autorización de publicación. Validación interna, no certificación independiente.

### Objeto y alcance

Este documento comunica las verificaciones internas de licenciamiento y custodia realizadas durante el desarrollo de EnzyModeler 2026 2.0.0.215 y el cierre del gestor privado 1.0-RC3. No se ha ejecutado un nuevo análisis de seguridad ni una prueba de penetración. La documentación se depura para su futura consulta pública sin revelar material operativo privado.

### Tres controles distintos

La firma de licencias Ed25519 protege la autenticidad e integridad de los documentos de licencia frente a la clave pública correspondiente. SHA-256 identifica contenido por su huella. Authenticode es la tecnología de firma de código de Windows que permite comprobar la integridad del software firmado y la identidad del editor mediante una cadena de confianza. Ninguno de estos tres mecanismos acredita por sí solo la seguridad global del programa. [S1, R1–R2]

| Control | Estado documentado |
|---|---|
| Firma de licencias Ed25519 | Utilizada en el sistema de licenciamiento. |
| Manifiestos SHA-256 | Empleados en el control de integridad y trazabilidad. |
| Authenticode del instalador 215 | El instalador interno documentado en F52 carecía de firma de código. La decisión de firma comercial sigue separada. |

### Evidencias anteriores al cierre

F52 registra el contraste de evidencias previas de 15 comprobaciones criptográficas, 22 del gestor y ocho módulos de integración, además de un contrato actualizado. Los recuentos se mantienen separados; no se presentan como una única batería independiente ni se añaden a los 1.088 casos científicos. No se atribuyen automáticamente al RC3. [S1]

### Activación y validación funcional

En el segundo ordenador Windows, el 26/12/2026, se documentaron la emisión de una licencia de ensayo con el gestor RC2, su importación en la versión 215, acceso Profesional, persistencia y retorno a Educación tras desactivación. Esta es evidencia dirigida para el producto instalado, no una prueba exhaustiva de seguridad ni de todos los flujos comerciales. [S1]

## Estado posterior del gestor y limitaciones

### Controles del RC3

La documentación posterior registra compilación y comprobaciones funcionales de RC3 en Windows: inicio, conservación del registro y material de firma, sugerencia de nombre, emisión y verificación de una licencia, comprobación del registro de auditoría y creación de una copia local verificada. El registro comercial inicial de producción se conservó vacío de clientes, pedidos y licencias según el resumen de consolidación y el registro de mejoras. La reconstrucción posterior de sus artefactos consta en F53C. Este informe no distribuye el gestor ni reproduce su operativa. [S2–S4]

### Custodia y privacidad

La documentación registra verificación de correspondencia del material público de producción, respaldo privado cifrado y copia íntegra del registro. Estos controles se limitan a las evidencias descritas; no demuestran ausencia de exposición, vulnerabilidades o pérdida de datos en todos los escenarios. No se publican claves, rutas de custodia, contraseñas, huellas de equipos, solicitudes, licencias emitidas, registros comerciales ni instaladores del gestor.

### Observación NTS y alcance de seguridad

El ensayo sin conexión informado por el operador no permite concluir que se obtuviera una nueva referencia horaria autenticada. El origen de la indicación no quedó determinado y la conectividad no fue instrumentada. La aclaración del mensaje se reserva para una futura versión. No se declara resuelta la observación ni demostrada una vulnerabilidad. Queda sin acreditar una protección temporal exhaustiva frente a manipulación, la migración de licencias antiguas, un ensayo integral de seguridad o la ausencia de secretos en formatos no examinados. [S1, S4]

### Condiciones para la distribución

El acuerdo del instalador conserva una referencia histórica a una candidata anterior; su adecuación contractual requiere revisión antes de autorizar ventas. La firma Authenticode del software no se sustituye por la firma de licencias. No existe en esta documentación certificación independiente de seguridad, garantía de invulnerabilidad ni evaluación formal de cumplimiento normativo.

## Referencias

[S1] Cierre documental F52, 26/12/2026. SHA-256: afa8a7deb0b523fcb4636ec3e36241036fe642cb4533bf8cfee3ece2198a1ac6.

[S2] Resumen F53B, 26/12/2026. [S3] Resumen F53C, 26/12/2026. [S4] Registro de mejoras y manual privado RC3, revisión posterior a F52. Originales restringidos.

[R1] RFC 8032, EdDSA: https://www.rfc-editor.org/info/rfc8032/

[R2] Microsoft Learn, Authenticode digital signatures: https://learn.microsoft.com/en-us/windows-hardware/drivers/install/authenticode

