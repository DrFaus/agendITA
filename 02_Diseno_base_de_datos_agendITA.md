# Diseño lógico de la base de datos

**Proyecto:** agendITA

*Modelo relacional y diccionario de datos*

**Identificador:** AG-DAT-01 **Versión:** 0.2 **Fecha:** 18/12/2026

**Estado:** Modelo lógico consolidado; pendiente de validación integral y diseño físico. No autoriza iniciar programación.

## 1. Propósito y alcance

Documentar la estructura de información requerida para agendITA. El modelo es lógico: no presupone un motor de base de datos, lenguaje o implementación. Los tipos se expresan de forma general. Se consolidan las decisiones sobre campos, valores iniciales y conservación de información; las restricciones técnicas se revisarán en la validación integral.

## 2. Modelo de entidades y relaciones

| Entidad | Identificador | Responsabilidad |
| --- | --- | --- |
| actividades | id_actividad | Registro vigente de cada actividad, observaciones e historial textual. |
| etiquetas | id_etiqueta | Catálogo de categorías y su disponibilidad para nuevas actividades. |
| ubicaciones | id_ubicacion | Catálogo opcional de lugares frecuentes. |

Relaciones (notación: 1 a N = uno a muchos):

| Origen (1) | Destino (N) | Vínculo lógico |
| --- | --- | --- |
| etiquetas | actividades | id_etiqueta; una actividad puede asociarse a cero o una etiqueta. |
| ubicaciones | actividades | id_ubicacion; una actividad puede asociarse a cero o una ubicación del catálogo. |

Las actividades son independientes. La duplicación crea otra actividad con identificador propio. El historial no se almacena en una tabla secundaria ni se conservan versiones completas.

## 3. Convenciones del diccionario

PK: clave primaria, única. FK: clave foránea que referencia un registro de otra entidad. El diccionario distingue captura automática, obligatoria y opcional. Los valores iniciales reducen la captura manual; los tipos físicos se definirán al elegir la tecnología. “Opcional” permite ausencia de información; la representación técnica de valores ausentes se definirá después.

## 4. Diccionario de actividades

Las fechas y horas programadas se almacenan por separado. Ambas fechas son obligatorias, mientras que las horas son opcionales de manera independiente. Una actividad puede registrarse sin horario, con una sola hora definida o con ambas. El usuario puede aceptar los valores predeterminados y registrar una actividad proporcionando únicamente su nombre.

| Campo | Tipo lógico | Obligatorio | Valor inicial | Significado |
| --- | --- | --- | --- | --- |
| id_actividad | Entero (PK) | Sí; automática | Identificador único generado por el sistema | Identidad persistente. |
| fecha_inicio | Fecha | Sí | Fecha actual o seleccionada | Inicio programado. |
| hora_inicio | Hora | No | Sin definir | Hora de inicio programada. |
| fecha_final | Fecha | Sí | Fecha de inicio | Final programado. |
| hora_final | Hora | No | Sin definir | Hora final programada. |
| id_etiqueta | Entero (FK) | No | Sin etiqueta | Categoría asociada. |
| nombre_tarea | Texto | Sí | Sin valor inicial | Nombre de la actividad. |
| descripcion | Texto | No | Vacío | Descripción de la actividad. |
| estatus | Categoría | Sí | Pendiente | Pendiente, suspendida, completada o cancelada. |
| prioridad | Categoría | Sí | Normal | Baja, normal o alta. |
| id_ubicacion | Entero (FK) | No | Sin definir | Referencia al lugar del catálogo. |
| ubicacion_libre | Texto | No | Vacío | Lugar escrito directamente. |
| nota_actividad | Texto | No | Vacío | Observaciones del usuario. |
| historial_cambios | Texto extenso | Sí; automática | Registro de creación | Reporte cronológico acumulativo. |
| fecha_creacion | Fecha y hora | Sí; automática | Fecha y hora de creación | Momento de registro. |
| ultima_modificacion | Fecha y hora | Sí; automática | Fecha y hora de creación | Momento de última modificación. |
| archivada | Booleano | Sí | Falso | Indica si la actividad está archivada. |

### Campos excluidos

Se excluyen definitivamente `fecha_inicio_real` y `fecha_final_real`: no se identificó una necesidad adicional de registro que justifique su captura. Tampoco se añaden campos de duración, día de semana, mes, año, tiempo restante, retraso ni puntuación de similitud; se calculan cuando se necesitan.

## 5. Catálogo de etiquetas

| Campo | Tipo lógico | Obligatorio | Valor inicial | Significado |
| --- | --- | --- | --- | --- |
| id_etiqueta | Entero (PK) | Sí; automática | Identificador único | Identidad de etiqueta. |
| nombre_etiqueta | Texto | Sí | Sin valor inicial | Nombre del catálogo. |
| color | Color | Sí | Predeterminado por el sistema | Representación en calendario. |
| descripcion | Texto | No | Vacío | Información adicional. |
| activa | Booleano | Sí | Verdadero | Disponibilidad para nuevas actividades; conserva los vínculos históricos. |

## 6. Catálogo de ubicaciones

| Campo | Tipo lógico | Obligatorio | Valor inicial | Significado |
| --- | --- | --- | --- | --- |
| id_ubicacion | Entero (PK) | Sí; automática | Identificador único | Identidad del lugar. |
| nombre_ubicacion | Texto | Sí | Sin valor inicial | Nombre del lugar. |
| descripcion | Texto | No | Vacío | Información adicional. |
| activa | Booleano | Sí | Verdadero | Disponibilidad para nuevas actividades. |

El modelo tiene tres tablas y 26 campos (17, 5 y 4). No se incorporan campos nuevos para la confirmación de eliminación.

## 7. Reglas de integridad y conservación

Los identificadores DAT se conservan desde la versión 0.1. Las reglas técnicas que no han recibido confirmación individual quedan previstas para revisión integral.

| ID | Regla lógica | Estado |
| --- | --- | --- |
| DAT-01 | Los identificadores son únicos, automáticos y no modificables por el usuario; duplicar una actividad genera una identidad nueva. | Acordada en concepto |
| DAT-02 | Las referencias a etiquetas y ubicaciones deben corresponder a registros existentes de sus respectivos catálogos. | Regla técnica propuesta |
| DAT-03 | Los dos campos de ubicación pueden estar vacíos, pero no llenarse simultáneamente. | Regla técnica propuesta |
| DAT-04 | Desactivar una etiqueta conserva las asociaciones históricas. Una actividad puede tener cero o una etiqueta. | Acordada |
| DAT-05 | Los valores vigentes reemplazan los anteriores y el reporte de cambios se amplía; no se almacenan versiones. | Acordada |
| DAT-06 | La aplicación genera fecha de creación y última modificación; ambas se inicializan al registrar la actividad. | Acordada en concepto |
| DAT-07 | La fecha final no puede ser anterior al inicio. Si las fechas son iguales y ambas horas están definidas, la hora final no puede ser anterior a la inicial. | Regla técnica propuesta |
| DAT-08 | Evitar nombres duplicados en cada catálogo (ignorar mayúsculas y espacios innecesarios) y conservar vínculos al renombrar. | Regla técnica propuesta |
| DAT-09 | El nombre de tarea no puede estar vacío ni contener solo espacios. | Regla técnica propuesta |
| DAT-10 | Estatus y prioridad admiten únicamente los valores definidos en el diccionario. | Acordada |
| DAT-11 | No se impide almacenar actividades con horarios simultáneos. | Regla técnica propuesta |
| DAT-12 | La eliminación definitiva de una actividad y su historial requiere confirmación reforzada mediante transcripción de un texto aleatorio; no se elimina automáticamente. | Acordada |
| DAT-13 | Una etiqueta o ubicación asociada a actividades no se elimina físicamente mientras existan asociaciones; se propone desactivarla o reasignar sus asociaciones antes de eliminarla. | Regla técnica propuesta |

### Conservación de actividades y catálogos

- Cancelar cambia el estatus y conserva datos e historial.
- Archivar conserva el registro y permite recuperarlo; el comportamiento de las consultas y el desarchivado se precisará en la especificación funcional.
- Eliminar definitivamente retira la actividad y su historial de la base de datos, únicamente después de una confirmación reforzada. El código de confirmación es transitorio, no se guarda en la base de datos y no constituye autenticación ni una prueba para distinguir personas de robots.
- La desactivación de catálogos preserva sus vínculos. La política de eliminación de registros de catálogo queda sujeta a validar las restricciones referenciales.

No se establece por ahora una longitud arbitraria para notas, descripciones o historial; los límites físicos, si fueran necesarios, se decidirán según la tecnología y las necesidades de conservación.

## 8. Historial y búsqueda

El historial registra texto generado por la aplicación, con fecha y hora de modificación, valores anteriores y nuevos de los campos cambiados y nota opcional del motivo. Ejemplo: «19/12/2026, 14:20. Se cambió la hora de inicio de 10:00 a 11:00. Motivo: cambio de disponibilidad». No se incorpora nota_cambios como columna separada.

La búsqueda consulta campos vigentes y puede buscar fragmentos en el historial. Dado que el historial es texto y no una colección de versiones estructuradas, no se garantiza reconstruir estados anteriores ni combinar con precisión sus atributos. Esta limitación es deliberada para simplificar el diseño.

## 9. Seguimiento de decisiones

| ID | Decisión | Estado |
| --- | --- | --- |
| PD-01 | Horarios opcionales independientes; ambas fechas requeridas, final igual a inicio por defecto. | Resuelta |
| PD-02 | Etiqueta opcional. | Resuelta |
| PD-03 | Prioridad baja, normal o alta; normal por defecto. | Resuelta |
| PD-04 | Exclusión de fechas reales de inicio y fin. | Resuelta |
| PD-05 | Eliminación definitiva con confirmación reforzada; archivado sin eliminación. Precisar políticas de catálogo, límites físicos y validación de restricciones técnicas. | Resuelta en concepto; detalles pendientes |
| PD-06 | Validar integridad del diseño completo, elegir tipos físicos, índices y tecnología de almacenamiento en la etapa de arquitectura. | Pendiente |

## 10. Trazabilidad

| Objetivo | Datos que lo soportan |
| --- | --- |
| OBJ-01 | Fechas y horas programadas; etiqueta y color; prioridad. |
| OBJ-02 | Nombre, descripción, estatus, nota de actividad, ubicación y archivada. |
| OBJ-03 | Historial_cambios y ultima_modificacion. |
| OBJ-04 | Catálogos de etiquetas y ubicaciones; ubicación libre. |
| OBJ-05 | Campos vigentes e historial textual. La puntuación se calcula al buscar. |

### Control documental

| Versión | Fecha | Descripción |
| --- | --- | --- |
| 0.1 | 18/12/2026 | Primera consolidación de acuerdos y propuestas; pendiente de validación integral. |
| 0.2 | 18/12/2026 | Consolidación de tres tablas y 26 campos; obligatoriedad, valores iniciales, fechas reales excluidas y política de eliminación protegida. |

Documentos relacionados: AG-VIS-01 (Visión y alcance) y AG-FUN-01 (Especificación funcional). Las referencias entre identificadores permiten rastrear objetivos, requisitos y datos. En revisiones posteriores se debe actualizar la versión y registrar los cambios aprobados.
