# Especificación de requisitos no funcionales

**Proyecto:** agendITA  
**Identificador:** AG-RNF-01 · **Versión:** 0.2 · **Fecha:** 20/12/2026  
**Estado:** Consideraciones generales aprobadas; métricas operativas y detalles técnicos propuestos para validación. No autoriza iniciar programación.

## 1. Propósito y alcance

Establecer las condiciones de calidad, privacidad, conservación de datos, rendimiento, compatibilidad y mantenibilidad bajo las que deberá funcionar agendITA. Los requisitos se expresan en términos verificables sin imponer por ahora un lenguaje, framework o motor de base de datos.

Documentos relacionados: AG-VIS-01, AG-DAT-01, AG-FUN-01, AG-UI-01 y AG-FLU-01. Los identificadores RNF describen cualidades y restricciones de operación; los RF describen operaciones del usuario.

## 2. Requisitos y criterios de aceptación

| ID | Aspecto | Requisito | Criterio de aceptación preliminar |
|---|---|---|---|
| RNF-01 | Disponibilidad sin Internet | Las funciones de agendITA deben poder utilizarse sin conexión a Internet. No requieren autenticación o verificación remota. | Con modo avión activo, crear, editar, duplicar, consultar, buscar, archivar, administrar catálogos y exportar/restaurar un archivo local. Ninguna operación debe quedar bloqueada por falta de Internet. |
| RNF-02 | Almacenamiento local | Las actividades, catálogos, historial y demás datos necesarios se conservarán en almacenamiento persistente del dispositivo. | Cerrar y volver a abrir la aplicación; la información guardada se conserva íntegramente. |
| RNF-03 | Privacidad | No requerir cuentas ni transmitir automáticamente actividades, notas, ubicaciones, historial o criterios de búsqueda a servidores externos. No incorporar sincronización, rastreo o servicios remotos para realizar las funciones del alcance inicial. | Verificar, durante el uso normal y sin compartir respaldos por decisión del usuario, que la aplicación no realiza comunicaciones de datos personales con servicios externos. |
| RNF-04 | Compatibilidad | La primera implementación será para Android. Considerar una adaptación futura a iOS sin imponer ahora desarrollo simultáneo. | Ejecutar y completar las pruebas funcionales en los dispositivos y versiones de Android que se definan en arquitectura. |
| RNF-05 | Respaldo completo | Permitir generar manualmente un archivo portátil con toda la información persistente de agendITA. El archivo deberá poder guardarse fuera del almacenamiento interno exclusivo de la aplicación. | Exportar una base de prueba con las tres tablas, elementos activos/inactivos, actividades archivadas, notas e historial; comprobar que el respaldo contiene los datos necesarios para la recuperación integral. |
| RNF-06 | Restauración segura | Permitir recuperar un respaldo desde un archivo elegido por el usuario, sustituyendo la base completa sin fusión y previa confirmación explícita. Validar antes de modificar los datos. | Restaurar un respaldo válido en una instalación de prueba y recuperar los registros y asociaciones. Un archivo inválido, incompleto o no compatible no debe destruir información existente. |
| RNF-07 | Integridad y consistencia | El resultado de una escritura debe ser íntegro; una interrupción no debe dejar una operación aplicada parcialmente ni romper asociaciones entre las tablas. | Simular una interrupción o error durante una edición, eliminación y restauración; los registros quedan en un estado consistente anterior o posterior a la operación, nunca intermedio. |
| RNF-08 | Rendimiento | La Agenda y la búsqueda deben conservar una respuesta fluida con al menos 10 000 actividades, incluyendo notas e historiales. | Medir con datos sintéticos representativos y dispositivo de referencia. Los objetivos provisionales se detallan en § 5. |
| RNF-09 | Usabilidad | Permitir el registro mínimo de una actividad con el nombre cuando se acepten los valores iniciales. Las funciones avanzadas estarán disponibles sin exigir su uso. | Un usuario puede crear una actividad a partir de su nombre y consultar Agenda sin completar información opcional. Los avisos de conflictos permiten continuar. |
| RNF-10 | Accesibilidad | Emplear texto legible, contraste suficiente, controles táctiles adecuados y estados que no dependan exclusivamente del color. | Comprobar lectura, navegación y operación con ajustes de tamaño de texto y ayudas de accesibilidad del dispositivo; las tarjetas indican etiqueta, prioridad y estatus con texto además de color. |
| RNF-11 | Mantenibilidad | Separar interfaz, lógica de negocio, cálculo de similitud y acceso a datos. Reutilizar los procesos de creación, edición, duplicación, búsqueda y filtrado. | Inspeccionar posteriormente la arquitectura y el código: las reglas fundamentales tienen una única implementación y pueden probarse sin depender de una pantalla específica. |
| RNF-12 | Portabilidad | Reducir dependencias innecesarias de la plataforma y conservar un modelo de datos y reglas funcionales independientes de Android. | Demostrar en arquitectura que la interfaz y las particularidades del sistema operativo están separadas de la lógica y del formato de información; no constituye una obligación de entregar una versión iOS inicial. |

## 3. Conectividad, privacidad y control de los datos

agendITA será una aplicación de uso personal, local y sin cuentas. El usuario podrá programar, consultar y conservar su información sin depender de la disponibilidad de un servidor. La aplicación no realizará sincronización automática.

La exportación manual permite que el usuario conserve una copia fuera de la aplicación, incluidos destinos seleccionados explícitamente por él. La decisión del usuario de copiar o compartir el archivo mediante las capacidades de su dispositivo no constituye sincronización automática de agendITA.

Los respaldos pueden contener información personal. Debe advertirse al usuario que el archivo requiere protección y que debe conservarlo en un lugar seguro. En la etapa de arquitectura deberán definirse el mecanismo de protección del almacenamiento y del archivo de respaldo, uso de permisos mínimos, compatibilidad de formato y tratamiento de las capacidades de copia del propio sistema operativo. No se presupone un método de cifrado, credenciales propias ni un servidor de recuperación.

La eliminación definitiva protege frente a errores humanos según RF-17. No se promete borrado forense de copias ya exportadas: esos archivos son copias independientes bajo control del usuario.

## 4. Conservación y recuperación

### 4.1 Contenido del respaldo

El respaldo completo debe representar de forma íntegra, como mínimo:

- Todas las actividades vigentes y archivadas y sus identificadores.
- Fechas, horas, estados, prioridades, texto de notas e historial completo y marcas de tiempo de creación y modificación.
- Catálogos de etiquetas y ubicaciones, tanto activos como inactivos, con sus identificadores y atributos.
- Relaciones de las actividades con los catálogos y ubicaciones de texto libre.
- Información necesaria para reconocer la versión del respaldo y determinar si es compatible.

Los datos calculados (retraso, puntuación de similitud, día de semana, entre otros) no requieren almacenarse en el respaldo. No es necesario añadir tablas o campos al modelo lógico de actividades para incorporar la exportación. El formato físico y el mecanismo de comprobación de integridad se especificarán en arquitectura.

### 4.2 Criterios de restauración

Antes de restaurar se debe validar que los datos del archivo son legibles, suficientes, coherentes, compatibles con la versión de la aplicación y respetan las restricciones del modelo. Una falla de validación o persistencia no debe dejar el dispositivo con datos parciales o eliminar inadvertidamente los datos existentes.

**Política aprobada:** restaurar sustituye la base local completa por la copia válida, sin combinar bases ni resolver duplicados. Si existen actividades o elementos de catálogo, explicar la sustitución y solicitar confirmación explícita antes de proceder. Incluso en una instalación vacía se solicita confirmación simple de la operación. La cancelación o falla deben preservar íntegramente la información previa; el mecanismo para recuperar el estado anterior durante una escritura se concretará en arquitectura. Como convención de interacción por validar, se propone reforzar la confirmación sobre una base no vacía con un texto aleatorio transitorio (UI-27).

El respaldo manual no implica que la aplicación pueda recuperar información perdida si el usuario no conservó una copia válida. No se incluye programación de respaldos automáticos ni almacenamiento remoto automático en el alcance inicial.

### 4.3 Incorporación a la especificación funcional

Exportar y restaurar son **funcionalidades**, aunque su necesidad surge de los requisitos no funcionales de conservación, privacidad e integridad. Se incorporan a AG-FUN-01 mediante RF-19 (exportar respaldo completo) y RF-20 (restaurar respaldo). La sustitución completa y confirmación explícita están aprobadas. La modalidad reforzada de confirmación se propone para validación; el formato se definirá en arquitectura.

AG-UI-01 representa las operaciones en UI-26 y UI-27, accesibles desde UI-12, con sus estados de éxito, cancelación y error. AG-FLU-01 las desarrolla en DF-11 y DF-12. Esta incorporación no supone agregar una sección principal independiente ni un sistema de cuentas.

## 5. Metas de rendimiento y capacidad

El requisito de trabajar fluidamente con 10 000 actividades ha sido aprobado. Para que pueda verificarse, establecemos las siguientes metas iniciales **propuestas**, sujetas a ajuste con pruebas. No representan mediciones de una aplicación existente.

| Operación | Meta inicial para arquitectura y pruebas |
|---|---|
| Abrir la Agenda y consultar un día/mes | Respuesta perceptible y contenido disponible en hasta 1 segundo, una vez iniciada la aplicación. |
| Abrir detalle | Hasta 0.5 segundos. |
| Registrar o editar | Hasta 1 segundo desde la confirmación hasta que se informa el resultado, sin contar tiempo de entrada de datos o decisión del usuario. |
| Búsqueda con 10 000 actividades | Primer lote de hasta 20 resultados disponibles en hasta 2 segundos, incluso en una consulta global ponderada representativa. |
| Paginación de una consulta calculada | Siguiente lote disponible en hasta 0.5 segundos. |
| Exportar y restaurar | Informar estado de la operación y evitar bloqueos aparentes; el tiempo objetivo se acordará al definir formatos y dispositivo de referencia. |

Condiciones preliminares de evaluación:
- Dispositivo Android de referencia y versión mínima acordados durante arquitectura; registrar modelo, configuración y versión en el plan de pruebas.
- Conjunto de 10 000 actividades con etiquetas, ubicaciones, notas e historiales de extensión variable, registros archivados, elementos inactivos y valores ausentes.
- Probar búsqueda con criterios estrictos solamente y con criterios ponderados múltiples y textuales, incluyendo búsqueda global.
- Realizar al menos 10 repeticiones por operación en condiciones definidas y reportar los tiempos observados; fijar el criterio estadístico formal de aceptación en el plan de pruebas.
- Diferenciar primera carga y consultas posteriores; no asumir que la aplicación deba mostrar o calcular visualmente todas las tarjetas a la vez.

Si las mediciones no cumplen una meta, revisar índices, estrategias de recuperación y componentes del algoritmo sin eliminar capacidades funcionales aprobadas.

## 6. Integridad y comportamiento ante fallos

- Las escrituras de una actividad, sus marcas de tiempo y su historial conforman una operación lógica indivisible.
- No permitir referencias inválidas, nombres duplicados en catálogos ni fechas o estatus fuera de las reglas establecidas.
- La eliminación de una actividad no elimina automáticamente sus catálogos.
- Una pérdida de conectividad no afecta la operación local.
- Frente a errores de escritura, almacenamiento insuficiente, archivo no válido o interrupciones, informar del problema de forma comprensible y conservar un estado consistente.
- No afirmar que el registro se guardó o que el respaldo se restauró hasta verificar el éxito de la operación.
- La aplicación no debe perder datos ya persistidos simplemente por salir o reiniciarse. El borrador de un formulario sin guardar se rige por las confirmaciones de AG-UI-01; aún no se exige recuperación automática de borradores.

El mecanismo técnico para satisfacer estos requisitos (transacciones, controles de integridad, manejo de errores y seguridad) se diseñará en AG-ARQ-01.

## 7. Accesibilidad y mantenibilidad

### 7.1 Accesibilidad

La interfaz deberá mantener una jerarquía visual simple, acciones comprensibles, legibilidad y separación de controles. No se debe utilizar únicamente el color para informar de estatus, prioridad, conflicto o retraso. Se deberá considerar la navegación con ayudas de accesibilidad del sistema, tamaños de fuente ampliados y áreas táctiles suficientes.

Como metas de diseño propuestas: contraste de texto normal de al menos 4.5:1 contra su fondo, escalado de texto sin pérdida de acciones importantes y áreas táctiles equivalentes a al menos 48 unidades de densidad independiente cuando sea viable. Se verificará su aplicación en los dispositivos definidos. La interfaz exacta no se restringe a un único tamaño de pantalla.

### 7.2 Mantenibilidad y portabilidad

Se debe distinguir entre:
- **Presentación:** pantallas, interacción, navegación y presentación de resultados.
- **Reglas funcionales:** registro, validación, estatus, retrasos, conflictos, historial, duplicación, catálogos y buscador.
- **Persistencia:** acceso a las tablas, operaciones indivisibles y exportación/restauración.

La documentación y las pruebas deberán conservar los identificadores de requisitos. La selección de tecnologías y convenciones de estructura, nombres y dependencias se realizará en arquitectura. No se exige una implementación simultánea para Android e iOS.

## 8. Decisiones aprobadas y pendientes

| Elemento | Estado |
|---|---|
| Android como primera plataforma; contemplar iOS a futuro. | Aprobado |
| Operación sin Internet, almacenamiento local, sin cuentas y sin sincronización automática. | Aprobado |
| Exportación y restauración manual de un respaldo completo. | Aprobado |
| Privacidad, consistencia, accesibilidad, portabilidad y mantenibilidad como requisitos. | Aprobado |
| Búsqueda fluida con 10 000 actividades. | Aprobado como objetivo general |
| Tiempos concretos de respuesta, método de medición y dispositivo/versiones de Android. | Propuestos, por validar en arquitectura y pruebas |
| Sustitución completa de la base local, sin fusión y con confirmación explícita. | Aprobado |
| Texto aleatorio como confirmación reforzada al restaurar sobre una base no vacía. | Propuesto, por validar |
| Mecanismo técnico de conservación y recuperación íntegra del estado previo hasta confirmar el éxito. | Pendiente de arquitectura |
| Formato del respaldo, compatibilidad de versiones, cifrado y mecanismo de protección de datos. | Pendiente de arquitectura y validación |
| Nueva interacción y flujos específicos de exportar/restaurar. | Incorporados en AG-UI-01 y AG-FLU-01; convenciones visuales por validar |

## 9. Control documental

| Versión | Fecha | Descripción |
|---|---|---|
| 0.1 | 20/12/2026 | Consolidación de las decisiones no funcionales aprobadas, criterios verificables y convenciones pendientes de validación. |
| 0.2 | 20/12/2026 | Se incorpora la política aprobada de restauración por sustitución completa y sus condiciones de integridad. |
