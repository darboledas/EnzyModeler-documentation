# EnzyModeler 2026

**IMA Scientific Software** · Versión 2.0.0.215 · Windows de 64 bits

[English](README.md) | [Manual](MANUALES/EnzyModeler_2026_Manual_ES_215_R1_REVISION.pdf) | [Validación científica](AUDITORIA_CIENTIFICA/EnzyModeler_215_Validacion_Cientifica_ES_R1.pdf)

> Repositorio de documentación y transparencia científica. Candidato documental R2, pendiente de autorización de publicación. El producto es propietario; este repositorio no distribuye el código fuente ni el instalador.

![Pantalla inicial de Educación](CAPTURAS/01_inicio.png)

EnzyModeler es una aplicación de escritorio especializada en cinética enzimática, modelización matemática, ajuste de velocidades iniciales y análisis de datos experimentales. Permite organizar observaciones y unidades, seleccionar modelos, estimar parámetros, evaluar diagnósticos y documentar resultados. Su espacio profesional incorpora herramientas de registro, análisis por lotes y simulación y ajuste de mecanismos de reacción.

Está dirigido a estudiantes, docentes de bioquímica y biotecnología, investigadores y laboratorios. Su objetivo es facilitar el análisis cuantitativo y la enseñanza de la cinética con criterios de trazabilidad y rigor, no sustituir el juicio experimental o validar automáticamente un método de laboratorio.

## Modelos y herramientas

| Área | Funciones documentadas |
|---|---|
| Velocidades iniciales | Michaelis–Menten; inhibición reversible competitiva, acompetitiva, no competitiva pura y mixta; reacción reversible Uni–Uni; cinética bisustrato; Hill; inhibición por sustrato. |
| Condiciones experimentales | Perfil de pH, Arrhenius, Eyring e inactivación térmica. |
| Alostería | Simulación de unión MWC y KNF. |
| Ajuste y diagnóstico | Mínimos cuadrados, parámetros, residuos, indicadores de ajuste e incertidumbre según el modelo y los datos. |
| Laboratorio profesional | Registro experimental, lotes, comparación de modelos; definición, simulación, comparación y ajuste de mecanismos de reacción. |
| Documentación de resultados | Gestión de proyectos, gráficas e informes, exportación y huellas de archivos según la operación. |

Las funciones adicionales del motor (IC50, unión fuerte/lenta, inhibición irreversible y curvas de progreso, ajuste global, entre otras) descritas en el capítulo 15 no implican acceso confirmado desde la interfaz de la versión 215.

![Ajuste de Michaelis–Menten con datos de demostración](CAPTURAS/02_ajuste.png)

![Gráfico de residuos de un ajuste](CAPTURAS/03_residuos.png)

![Simulación de un mecanismo con datos sintéticos](CAPTURAS/04_mecanismo.png)

Capturas reales de la edición 215 conservadas en la documentación: interfaz española, vistas de la aplicación instalada y de componentes en el entorno documental. Los datos son sintéticos o de demostración.

## Modalidades

| | Educación | Laboratorio profesional |
|---|---|---|
| Modalidad prevista | Gratuita | Licencia comercial válida |
| Aprendizaje, modelos y ejemplos | Entorno básico | Entorno de análisis |
| Registro experimental | No incluido como herramienta profesional | Con licencia válida |
| Lotes y comparación de modelos | No incluidos como herramientas profesionales | Con licencia válida |
| Simulación, comparación y ajuste de mecanismos | No incluidos como herramientas profesionales | Con licencia válida |

Resumen basado en el manual R1, sujeto a confirmación de las prestaciones y condiciones aplicables antes del lanzamiento. Una vista DEMO no habilita el uso profesional. El precio definitivo y los términos de adquisición se anunciarán por los canales autorizados; no se aceptan compras a través de este repositorio.

## Validación científica y técnica

La regresión del 25/12/2026 documenta **1.088 casos de prueba científica distintos superados en 34 módulos**, sin fallos, errores ni omisiones declarados, sobre las fuentes identificadas de la versión 215. Los ensayos dirigidos de instalación, activación y desinstalación realizados en Windows son un alcance distinto y no una repetición de dicha batería sobre el ejecutable instalado.

Los antecedentes frente a datos de referencia NIST StRD se describen con su fecha, alcance y tolerancias; no constituyen una certificación ni respaldo del NIST. La documentación está destinada al escrutinio de terceros; es validación interna, no certificación independiente. No se garantiza la idoneidad de un modelo ni la exactitud de todos los análisis.

| Documentación | PDF |
|---|---|
| Manual de usuario | [Español](MANUALES/EnzyModeler_2026_Manual_ES_215_R1_REVISION.pdf) · [Inglés](MANUALES/EnzyModeler_2026_Manual_EN_215_R1_REVISION.pdf) |
| Informe científico detallado | [Español](AUDITORIA_CIENTIFICA/EnzyModeler_215_Validacion_Cientifica_ES_R1.pdf) · [Inglés](AUDITORIA_CIENTIFICA/EnzyModeler_215_Scientific_Validation_EN_R1.pdf) |
| Resumen ejecutivo | [Español](AUDITORIA_CIENTIFICA/EnzyModeler_215_Resumen_Ejecutivo_ES_R1.pdf) · [Inglés](AUDITORIA_CIENTIFICA/EnzyModeler_215_Executive_Summary_EN_R1.pdf) |
| Validación técnica | [Español](AUDITORIA_TECNICA/EnzyModeler_215_Validacion_Tecnica_ES_R1.pdf) · [Inglés](AUDITORIA_TECNICA/EnzyModeler_215_Technical_Validation_EN_R1.pdf) |
| Seguridad y licenciamiento | [Español](AUDITORIA_SEGURIDAD/EnzyModeler_215_Seguridad_Licenciamiento_ES_R1.pdf) · [Inglés](AUDITORIA_SEGURIDAD/EnzyModeler_215_Security_Licensing_EN_R1.pdf) |
| Validación Windows | [Español](VALIDACION_WINDOWS/EnzyModeler_215_Validacion_Windows_ES_R1.pdf) · [Inglés](VALIDACION_WINDOWS/EnzyModeler_215_Windows_Validation_EN_R1.pdf) |

- [Resultados por módulo (CSV bilingüe)](AUDITORIA_CIENTIFICA/Scientific_validation_module_results_215.csv)
- [Ejemplos del manual (CSV e instrucciones)](MANUALES/EJEMPLOS/)
- [Notas de versión y limitaciones](RELEASE_NOTES/2.0.0.215_ES.md)
- [Manifiesto SHA-256 de esta documentación](SHA256SUMS.txt) · [Cómo verificarlo](INTEGRITY.md)

## Requisitos e instalación

- Distribución construida para Windows de 64 bits; entorno de ejecución incluido.
- Ensayo dirigido en Windows 11 Pro Education, compilación 26300, de 64 bits, con una cuenta nueva. No se han certificado requisitos mínimos de RAM, todas las configuraciones ni otras versiones de Windows.
- Obtener el instalador exclusivamente de un canal autorizado cuando se anuncie. Verificar identidad y SHA-256 respecto a una referencia fiable. Consultar el capítulo 2 del manual para instalar, actualizar o desinstalar y el capítulo 3 para activar una licencia.
- Los manuales se distribuyen separadamente; no están integrados en el instalador 215.

### Limitaciones conocidas

La indicación NTS sin conexión no demuestra que se haya obtenido una nueva referencia horaria autenticada. El instalador conserva una referencia histórica a un candidato interno; la coherencia de las condiciones de distribución debe resolverse antes de comercializar. La reconstrucción documentada no acredita identidad binaria exacta. La firma de licencias Ed25519 no equivale a firma de código Authenticode. No se han acreditado exhaustivamente actualización, migración de licencias, todos los escenarios de seguridad o todos los equipos.

## Adquisición, contacto y derechos

Web oficial: [imascientific.es](https://imascientific.es) (actualmente, página corporativa provisional). Contacto corporativo: [info@imascientific.es](mailto:info@imascientific.es). Los canales de adquisición, precios y condiciones comerciales se comunicarán una vez aprobados. Consulte las [pautas de soporte](SUPPORT.md) y el [aviso de propiedad intelectual](NOTICE.md). No publique datos personales, solicitudes o archivos de licencia, ni datos experimentales confidenciales.

EnzyModeler y su código son propietarios. Este repositorio contiene exclusivamente documentación; todavía no se ha autorizado la distribución comercial. Los informes y manuales R1 adjuntos conservan su estado original de revisión y se ofrecen como ediciones para examen, no como certificación independiente.
