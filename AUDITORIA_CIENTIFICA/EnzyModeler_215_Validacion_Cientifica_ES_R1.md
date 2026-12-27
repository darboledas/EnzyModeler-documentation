# Informe de validación científica

**IMA Scientific Software** · EnzyModeler 2026 · versión 2.0.0.215 · edición documental R1 · 27/12/2026

Edición destinada a revisión pública, pendiente de autorización de publicación. Validación interna, no certificación independiente.

| Casos superados de 1.088 | Módulos de prueba | Fallos, errores u omisiones declarados |
|---|---|---|
| 1.088 | 34 | 0 |

### Objeto y alcance

EnzyModeler es una aplicación propietaria de cinética enzimática, ajuste de datos y simulación de mecanismos. Este informe comunica los resultados documentados de su motor científico, sin exponer el código fuente ni los mecanismos privados de licenciamiento. La edición R1 es una revisión documental de la evidencia existente; no se ha repetido ninguna prueba ni realizado una nueva compilación.

### Conclusión principal

La regresión del 25 de diciembre de 2026 sobre el conjunto de fuentes identificado de la versión 2.0.0.215 registró 1.088 casos distintos ejecutados y superados en 34 módulos. El resumen de ejecución y la tabla del informe científico coinciden fila a fila. Los 230 casos de la ejecución preliminar están incluidos y no se suman de nuevo. [E1–E2]

### Método de identificación

El manifiesto de construcción identifica 459 archivos fuente y de prueba. En el recorrido registrado, 456 coincidieron inicialmente y tres se recuperaron de otras copias por coincidencia exacta de SHA-256. Se contrastaron el conjunto reconstruido y la copia de ejecución frente al manifiesto. El resumen declara verificación final de fuentes, copia e instalador. No equivale a repetir las pruebas sobre el ejecutable congelado. [E1–E2]

### Entorno registrado

Windows de 64 bits; Python 3.12.10, NumPy 2.5.5, SciPy 1.18.1 y PySide6 6.12.1. Los módulos se ejecutaron por separado con perfiles aislados mediante unittest. Se registraron resultados estructurados, identificadores y logs. Los 95,531 segundos acumulados incluyen arranque de procesos; no son una medida comparativa de rendimiento. [E1–E2]

### Criterio de aceptación de la batería

Cada módulo debía terminar con código de salida cero, ejecutar al menos un caso y declarar todos superados, sin fallos, errores, omisiones, fallos esperados, éxitos inesperados ni identificadores duplicados. Los 34 módulos satisfacen estos criterios según el resumen. No se infiere que todos los dominios de parámetros, modelos o combinaciones posibles estén cubiertos. [E1]

## 2. Resultados por módulo (1 de 2)

Identificadores S01–S34 asignados para este informe. Las denominaciones son descripciones editoriales de las baterías existentes, no nombres de archivos internos. Cada fila corresponde a un módulo, sin desagregar casos individuales.

| ID público | Área de prueba | Ejecutados | Superados |
|---|---|---|---|
| S01 | Análisis de IC50 | 32 | 32 |
| S02 | Ajuste de mecanismos | 36 | 36 |
| S03 | Unión lenta | 17 | 17 |
| S04 | Ajuste global de inhibición | 25 | 25 |
| S05 | Unión fuerte | 16 | 16 |
| S06 | Integración de mecanismos | 57 | 57 |
| S07 | Exactitud de mecanismos | 47 | 47 |
| S08 | Observables de mecanismos | 80 | 80 |
| S09 | Conservación | 41 | 41 |
| S10 | Monitorización de conservación | 52 | 52 |
| S11 | Comparación de mecanismos | 26 | 26 |
| S12 | Jacobianos de mecanismos | 51 | 51 |
| S13 | Ecuaciones diferenciales de mecanismos | 41 | 41 |
| S14 | Sistemas rígidos | 51 | 51 |
| S15 | Validación de mecanismos | 39 | 39 |
| S16 | Serialización de mecanismos | 54 | 54 |
| S17 | Mecanismos de reacción | 42 | 42 |

Los resultados visibles son recuentos de ejecución, no magnitudes de error numérico. La segunda parte de la tabla conserva los módulos restantes.

## 3. Resultados por módulo (2 de 2)

| ID público | Área de prueba | Ejecutados | Superados |
|---|---|---|---|
| S18 | Estequiometría | 32 | 32 |
| S19 | Ley de acción de masas | 43 | 43 |
| S20 | Regresión de acción de masas | 26 | 26 |
| S21 | Mecanismos: recorrido integral | 40 | 40 |
| S22 | Ajuste de mecanismos de referencia | 32 | 32 |
| S23 | Editor de mecanismos | 28 | 28 |
| S24 | Experimentos en mecanismos | 28 | 28 |
| S25 | Entorno de trabajo de mecanismos | 24 | 24 |
| S26 | Regresión de unión lenta I | 12 | 12 |
| S27 | Regresión de unión lenta II | 8 | 8 |
| S28 | Ajuste de curvas de progreso | 15 | 15 |
| S29 | Ciencia de curvas de progreso | 10 | 10 |
| S30 | Inhibición irreversible | 20 | 20 |
| S31 | Referencias de pH | 24 | 24 |
| S32 | Validación comparativa | 24 | 24 |
| S33 | Inhibición clásica | 4 | 4 |
| S34 | Regresión de precisión | 11 | 11 |
|  | Total | 1088 | 1088 |

Totales recalculados: 1.088 ejecutados, 1.088 superados; 34/34 módulos con salida cero. En los registros estructurados, todos los demás contadores son cero. El fichero CSV complementario contiene las mismas filas bilingües y contadores.

### Lectura científica de la matriz

Las filas cubren inhibición, integración y exactitud, observables, estequiometría, conservación, ecuaciones diferenciales, Jacobianos, rigidez y ajuste de parámetros, además de ejercicios funcionales del entorno de mecanismos. La matriz permite comprobar recuentos, pero no permite asignar cada caso a una ecuación, tolerancia o dataset concreto sin los registros primarios. No debe interpretarse como una certificación exhaustiva de cada modelo del catálogo.

### Precisión y ajuste

La regresión incluye baterías denominadas exactitud de mecanismos, Jacobianos, ajuste de mecanismos de referencia y regresión de precisión (S07, S12, S22 y S34). Los recuentos no son una medida del error absoluto ni relativo de todas las funciones. Para el contraste cuantitativo con referencias numéricas se documenta por separado el antecedente NIST de la página siguiente.

## 4. Comparación con referencias NIST (antecedente)

El acta de verificación del paso 203 (11/12/2026) documenta un ensayo interno de ajuste no lineal frente a dos conjuntos públicos del programa Statistical Reference Datasets (StRD) del NIST. Misra1a contiene 14 observaciones y BoxBOD 6. Ambos usan el modelo exponencial de dos parámetros y = b1(1 − exp(−b2 x)). [E3, R1–R2] Se trata de un antecedente de desarrollo, no de nuevas mediciones de la versión 215.

El modelo se representa con la ecuación diferencial dC/dt = q − kC, C(0)=0. Con t=x/L y C=y/U, k=b2·L y q=b1·b2·L/U; se recuperan b1=Uq/k y b2=k/L. El objetivo original es U² veces el normalizado. Es una equivalencia matemática, no una interpretación de los datos como cinética enzimática física.

La matriz histórica empleó tres inicios publicados por conjunto y cuatro métodos de integración (RK45, DOP853, Radau, BDF): 24 ajustes principales. Cuatro comprobaciones adicionales incluyeron ajuste, para 28 ajustes dentro de 32 identidades; las restantes cubrieron también procedencia, objetivo de referencia, coordenadas, orden de registros y exportación. Se contrastaron las coberturas en Linux, Windows aislado y Windows activo. Los errores siguientes son máximos de los 28 ajustes en Windows activo según el acta. [E3]

| Magnitud | Umbral previo | Máximo observado |
|---|---|---|
| Error relativo en parámetros | 5 × 10⁻⁵ | 8,04598119182 × 10⁻⁶ |
| Error relativo del objetivo vs. NIST | 2 × 10⁻⁶ | 8,16569559719 × 10⁻⁷ |
| Diferencia relativa: objetivo numérico vs. forma cerrada | 2 × 10⁻⁶ | 8,16526553876 × 10⁻⁷ |

Los tres máximos históricos quedan por debajo de sus umbrales definidos antes de la ejecución. El objetivo recalculado con Decimal (70 cifras) en parámetros publicados fue aproximadamente 0,124551388944 para Misra1a y 1168,008876556 para BoxBOD; coincidencia relativa ≤ 2 × 10⁻⁹ con las referencias publicadas según E3. Se usó ajuste no ponderado, sin atribuir errores estándar de NIST a desviaciones instrumentales.

Vínculo con 215: la regresión 37 R2 incluye un módulo de ajuste de mecanismos de referencia con 32/32 casos superados (S22). El resumen no aporta métricas por ajuste ni permite por sí solo afirmar identidad completa de casos y umbrales con el paso 203. Por ello no se transfieren las cifras históricas a la versión instalada, ni se afirma una certificación o aval de NIST, garantía de mínimo global o validación química.

## 5. Alcance, limitaciones y trazabilidad

### Distinción entre fuentes y producto instalado

La prueba dirigida del 26/12/2026 en un segundo ordenador con Windows 11 de 64 bits (compilación 26300) documentó instalación, inicio en Educación, activación Profesional, persistencia, retorno a Educación tras desactivación y desinstalación. La desconexión fue comunicada por el operador, no instrumentada. La prueba no equivale a validar todos los cálculos del binario, una instalación completamente limpia ni todos los escenarios de migración, actualización y conectividad. [E4]

### Observaciones conocidas

La indicación de referencia NTS sin conexión no demuestra una nueva autenticación horaria. El acuerdo del instalador conserva una referencia histórica a una candidata anterior; sus condiciones comerciales requieren reconciliación antes de la distribución. No consta certificación de reconstrucción autónoma sin red en una máquina independiente. [E4]

### Naturaleza y límites de la revisión

La verificación de esta edición es documental: se cotejaron 34 filas, se recalcularon sus sumas y se verificó la huella del resumen contra el informe científico. Los registros individuales de casos y las 34 huellas de logs no se recalcularon en esta revisión; sus resultados son los declarados por la ejecución original. Los informes históricos no se suman al total de 1.088. No se estima cobertura de código, precisión universal, validez clínica ni fiabilidad en todos los entornos.

### Transparencia con protección del producto

Las cifras, el protocolo general, las referencias externas y el CSV agregado se ofrecen para examen crítico. El código propietario, logs no anonimizados, datos personales, identificadores técnicos de equipos, claves, licencias y expedientes privados no forman parte del material destinado a publicación. Los resultados no constituyen una auditoría independiente ni un aval de terceros.

## Fuentes documentales e identificadores

[E1] Resumen estructurado de ejecución 37 R2, 25/12/2026. SHA-256: c5eed0b7a6e6bf5607e62c1811f806a15c372b685989b243bff703a651a457ad. Original archivado de acceso restringido.

[E2] Informe científico de fuentes de la versión 215, capítulo 4, tabla 4.1 (25/12/2026), recuperado del expediente F52. Original interno; resultados agregados reproducidos en esta edición.

[E3] Acta de verificación del paso 203, 11/12/2026, sección de contraste NIST. Antecedente interno documentado.

[E4] Cierre documental F52 de la versión 215, 26/12/2026. SHA-256: afa8a7deb0b523fcb4636ec3e36241036fe642cb4533bf8cfee3ece2198a1ac6. Original interno.

[R1] NIST StRD, Misra1a: https://www.itl.nist.gov/div898/strd/nls/data/misra1a.shtml

[R2] NIST StRD, BoxBOD: https://www.itl.nist.gov/div898/strd/nls/data/boxbod.shtml

R1–R2 identifican las referencias de terceros. Los enlaces oficiales se comprobaron durante la preparación documental. SHA-256 identifica contenido, no certifica autoría ni resultados.

Archivo complementario: Scientific_validation_module_results_215.csv. Las etiquetas públicas S01–S34 permiten relacionar el informe con su tabla sin revelar nombres internos.

