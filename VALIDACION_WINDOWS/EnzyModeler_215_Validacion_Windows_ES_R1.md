# Informe de validación en Windows

**IMA Scientific Software** · EnzyModeler 2026 · versión 2.0.0.215 · revisión R1 · 27/12/2026

Edición destinada a revisión pública, pendiente de autorización de publicación. Validación interna, no certificación independiente.

### Objeto y entorno

Prueba funcional dirigida de instalación, activación, persistencia, desactivación y desinstalación de EnzyModeler 2026 2.0.0.215, realizada el 26/12/2026 en un segundo ordenador con Windows 11 Pro Education, compilación 26300, de 64 bits y una cuenta nueva de pruebas. Esta configuración no constituye una instalación completamente limpia certificada. La detección de alias de Python no demuestra la ausencia de otras instalaciones de Python. [W1–W2]

### Identificación del instalador examinado

El instalador tiene 82.504.255 bytes y su SHA-256 registrado y comprobado en el ensayo es: dfce6374a76ab25dd9ed076c3634a946f207a886249301ca40d45bddf8a1aa59. No se han vuelto a calcular los hashes del instalador ni reejecutado la prueba durante esta revisión documental.

| Escenario observado | Resultado y alcance |
|---|---|
| Instalación interactiva | Asistente finalizado correctamente. |
| Primer inicio | Arranque en modalidad Educación. |
| Acceso Profesional sin licencia | Aparece diálogo de gestión de licencias. |
| Importación de licencia de ensayo | Activación Profesional observada. |
| Acceso y persistencia Profesional | Confirmados por el operador al cerrar y abrir. |
| Importación y persistencia sin conexión | Comunicadas por el operador, sin registro instrumental de conectividad. |
| Desactivación local | Retorno a Educación y solicitud de licencia al intentar acceso Profesional, según operador. |

### Límite de la prueba de activación

La licencia de ensayo se emitió con el gestor privado RC2. Los ensayos propios de RC3 son posteriores y se documentan separadamente. No se afirma que la batería científica de 1.088 casos de las fuentes se haya repetido en este ordenador o sobre el programa instalado.

## Desinstalación y observaciones

### Comprobación de retirada

El asistente de Windows y las evidencias de la prueba muestran la retirada de la versión 215. Un informe de comprobación del 26/12/2026 registra los siguientes valores, cotejados con el JSON original conservado en el expediente. [W1–W3]

| Comprobación postdesinstalación | Resultado registrado |
|---|---|
| Ejecutable conservado | No |
| Carpeta de instalación conservada | No |
| Instalaciones registradas coincidentes | 0 |
| Procesos activos coincidentes | 0 |
| Accesos directos coincidentes | 0 |

### Interpretación y límites

Los resultados se limitan a las rutas, registros, procesos y nombres examinados durante la prueba. No acreditan la ausencia de cualquier dato residual de usuario ni la preservación de proyectos no probados. Tampoco se verificaron de forma exhaustiva mecanismos de actualización, migración de licencias antiguas, instalaciones silenciosas, otras versiones de Windows o todas las configuraciones posibles.

### Observación pendiente de la interfaz NTS

El operador informó de funcionamiento en modo avión y de una indicación horaria que no distinguía inequívocamente una nueva referencia autenticada de otra referencia disponible. No se instrumentó la conectividad ni se determinó el origen de la hora; no cabe afirmar una nueva autenticación, ni una vulnerabilidad demostrada. Se mantiene la observación pendiente para una actualización posterior y la advertencia del manual.

### Conclusión

El recorrido dirigido documentado fue satisfactorio dentro de su alcance. Una prueba realizada en un segundo ordenador no constituye certificación por una entidad independiente, ni valida todas las funciones científicas o la instalación en todos los equipos. La referencia histórica del acuerdo del instalador continúa pendiente de revisión contractual antes de la distribución comercial.

## Referencias

[W1] Cierre documental F52 de 26/12/2026. SHA-256: afa8a7deb0b523fcb4636ec3e36241036fe642cb4533bf8cfee3ece2198a1ac6.

[W2] Adenda del ensayo de instalación y licenciamiento F45, 26/12/2026.

[W3] JSON original de comprobación postdesinstalación F45I, 26/12/2026. SHA-256: 03327c2294312b6b7763976aff50e1166590b7237633f7cac18ddd40db6ce2bb.

Los originales, capturas e identificadores privados se conservan en el expediente interno. Los valores publicados se limitan a resultados no identificativos.

