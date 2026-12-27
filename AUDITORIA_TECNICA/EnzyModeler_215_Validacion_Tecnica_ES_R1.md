# Informe de validación técnica

**IMA Scientific Software** · EnzyModeler 2026 · versión 2.0.0.215 · revisión R1 · 27/12/2026

Edición destinada a revisión pública, pendiente de autorización de publicación. Validación interna, no certificación independiente.

### Objeto y alcance

Este informe documenta la integridad, trazabilidad, construcción y conservación de EnzyModeler 2026 2.0.0.215, a partir de controles ejecutados durante el desarrollo y cierre del 26/12/2026. La edición R1 es una revisión documental: no se ha reconstruido, instalado ni modificado el software. El programa y sus fuentes siguen siendo propietarios.

### Identificación de la compilación congelada

El cierre F52 identifica el ejecutable y el instalador examinados. El resumen de consolidación F53B vuelve a registrar la misma huella del instalador en la copia maestra. Son huellas de los artefactos documentados, no valores recalculados sobre sus bytes durante esta revisión. [T1–T2]

| Elemento | Resultado documentado |
|---|---|
| Ejecutable 2.0.0.215 (SHA-256) | 9ef96fb22a9e096ec67711e1a9d4e956e6c65ff52d80c82516d074c40c95652a |
| Instalador 2.0.0.215 (SHA-256) | dfce6374a76ab25dd9ed076c3634a946f207a886249301ca40d45bddf8a1aa59 |
| Tamaño del instalador | 82.504.255 bytes |
| Firma de código | El instalador interno se registró sin firma Authenticode. |
| Archivos fuente identificados | 459 |
| Archivos de distribución verificados | 1293 |

### Comparación entre versiones 214 y 215

Los dos manifiestos de construcción contienen 459 entradas cada uno: 442 contenidos idénticos y 17 modificados; ninguna entrada añadida ni eliminada. La comparación de bytes identifica diferencias, pero no demuestra equivalencia funcional de los archivos modificados. Los 1.088 casos de la regresión científica corresponden a las fuentes identificadas de la 215; no constituyen una regresión integral sobre el ejecutable. [T1, T4]

### Entorno de construcción y conservación

El expediente registra Python 3.12.10 de 64 bits, NumPy 2.5.5, SciPy 1.18.1 y Qt/PySide6 6.12.1. Se documentan recursos de terceros y manifiestos de integridad; la lista de recursos no equivale por sí misma a una auditoría de licencias de dependencias ni a certificación de ausencia de vulnerabilidades. [T1, T4]

## Reconstrucción, distribución y límites

### Reconstrucción desde la carpeta maestra

El resultado F53C, del 26/12/2026, documenta que la integridad de la maestra fue satisfactoria y que se reconstruyeron tanto el ejecutable y el instalador de EnzyModeler como los correspondientes al gestor privado RC3, sin modificar la maestra. La reconstrucción de EnzyModeler produjo 1.293 archivos de distribución. No se realizó una instalación del resultado reconstruido en esa fase. [T3]

| Comprobación de F53C | Resultado |
|---|---|
| Ejecutable e instalador de EnzyModeler | Reconstruidos; nuevas huellas SHA-256. |
| Gestor privado RC3 | Ejecutable e instalador reconstruidos. |
| Instalación de la reconstrucción | No realizada en esta fase. |
| Identidad binaria con la versión congelada | No acreditada: los hashes del ejecutable e instalador reconstruidos difieren de los registrados en F52. |
| Reconstrucción autónoma sin red en otro ordenador | No acreditada en la evidencia revisada. |

### Integridad y distribución

SHA-256 permite verificar que una copia coincide con el contenido de referencia, pero no autentica por sí mismo al editor. Si se firma, recompila o modifica un artefacto, cambian sus bytes y debe registrarse su nueva identidad y verificaciones aplicables. No debe sustituirse silenciosamente el instalador congelado por una reconstrucción. La firma de código y la revisión del acuerdo comercial del instalador permanecen separadas de este informe.

### Conservación y limitaciones

La copia maestra fue verificada en F53B. El titular informa de un respaldo externo verificado; no se ha inspeccionado ese soporte en esta revisión. Se conservan informes de archivo histórico adicionales; los resultados históricos no acreditan por sí mismos equivalencia ni cobertura total de la versión 215. La instalación y desinstalación dirigidas se describen en el informe Windows complementario. No se acredita una certificación independiente, reproducibilidad binaria exacta ni conformidad jurídica.

## Referencias de trazabilidad

[T1] Cierre documental F52, 26/12/2026. SHA-256: afa8a7deb0b523fcb4636ec3e36241036fe642cb4533bf8cfee3ece2198a1ac6.

[T2] Resumen de copia maestra F53B, 26/12/2026. SHA-256: 5de1b92ac15604cc08c390b1d48b82212590a2a9471364eaf2980a1ef0576ae5.

[T3] Resumen de reconstrucción F53C, 26/12/2026. SHA-256: 2262243b84d98d7eed846185c132d647e921d4a6669c975caff0b9c21bb7889d.

[T4] Adenda 39–41 e informe científico de fuentes de la versión 215, 25/12/2026. Originales archivados privadamente. Los hashes identifican evidencia, no certifican autoría.

