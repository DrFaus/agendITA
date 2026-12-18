# Diseño lógico de la base de datos

**Proyecto:** agendITA

*Modelo relacional y diccionario de datos*

**Identificador:** AG-DAT-01 **Versión:** 0.1 **Fecha:** 18/12/2026

**Estado:** Borrador de trabajo; no autoriza iniciar programación.

## 1. Propósito y alcance

Documentar la estructura de información requerida para agendITA. El modelo es lógico: no presupone un motor de base de datos, lenguaje o implementación. Los tipos se expresan de forma general. La selección definitiva de restricciones y valores predeterminados sigue abierta.

## 2. Modelo de entidades y relaciones

| Entidad | Identificador | Responsabilidad |
| --- | --- | --- |
| actividades | id_actividad | Registro vigente de cada actividad, observaciones e historial textual. |
| etiquetas | id_etiqueta | Catálogo de categorías y su disponibilidad para nuevas actividades. |
| ubicaciones | id_ubicacion | Catálogo opcional de lugares frecuentes. |

Relaciones (notación: 1 a N = uno a muchos):

| Origen (1) | Destino (N) | Vínculo lógico |
| --- | --- | --- |
| etiquetas | actividades | id_etiqueta; una actividad puede asociarse como máximo a una etiqueta. Obligatoriedad pendiente. |
| ubicaciones | actividades | id_ubicacion; una actividad puede asociarse a cero o una ubicación del catálogo. |

Las actividades son independientes. La duplicación crea otra actividad con identificador propio. El historial no se almacena en una tabla secundaria ni se conservan versiones completas.

## 3. Convenciones del diccionario

PK: clave primaria, única. FK: clave foránea que referencia un registro de otra entidad. Los tipos y la captura indicados a continuación son propuestas, salvo las decisiones expresamente acordadas. “Opcional” permite ausencia de información; la representación técnica de valores ausentes se definirá después.

## 4. Diccionario de actividades

Las fechas y horas de planificación se almacenan por separado. Esta decisión facilita su comprensión y las búsquedas independientes por fecha u hora; no exige una tecnología específica.

| Campo | Tipo lógico | Captura / regla propuesta | Significado |
| --- | --- | --- | --- |
| id_actividad | Identificador (PK) | Automática; único | Identidad persistente de la actividad. |
| fecha_inicio | Fecha | Obligatoria; fecha seleccionada o actual | Inicio programado. |
| hora_inicio | Hora | Opcional; por confirmar | Hora programada de inicio. |
| fecha_final | Fecha | Obligatoria; inicio por defecto | Final programado. |
| hora_final | Hora | Opcional; por confirmar | Hora programada de finalización. |
| id_etiqueta | Identificador (FK) | Selección; obligatoriedad pendiente | Categoría asociada. |
| nombre_tarea | Texto | Obligatoria (propuesta) | Nombre de la actividad. |
| descripcion | Texto | Opcional | Descripción previa de la actividad. |
| estatus | Categoría | Pendiente por defecto (propuesta) | Estado vigente: pendiente, suspendida, completada o cancelada. |
| prioridad | Categoría | Selección; niveles y valor inicial pendientes | Importancia asignada por el usuario. |
| id_ubicacion | Identificador (FK) | Opcional; excluyente con ubicación libre | Referencia al lugar del catálogo. |
| ubicacion_libre | Texto | Opcional; excluyente con id_ubicacion | Lugar escrito por el usuario. |
| nota_actividad | Texto | Opcional | Observaciones sobre la actividad. |

## 4. Diccionario de actividades (continuación)

| Campo | Tipo lógico | Captura / regla propuesta | Significado |
| --- | --- | --- | --- |
| historial_cambios | Texto extenso | Automática; acumulativo | Reporte cronológico de cambios. |
| fecha_creacion | Fecha y hora | Automática al registrar | Momento de creación. |
| ultima_modificacion | Fecha y hora | Automática al modificar | Momento de la última modificación. |
| archivada | Booleano | No por defecto (propuesta) | Indica si la actividad fue archivada. |

### Campos provisionales no incorporados en el modelo base

fecha_inicio_real y fecha_final_real: se consideran candidatos a eliminación al cerrar esta etapa. Si no se identifica una necesidad distinta de la información programada y su historial, no se incorporarán. No se añaden campos de duración, día de semana, mes, año, tiempo restante, retraso ni puntuación de similitud: se calculan cuando se necesitan.

## 5. Catálogo de etiquetas

| Campo | Tipo lógico | Descripción |
| --- | --- | --- |
| id_etiqueta | Identificador (PK) | Identidad de la etiqueta. |
| nombre_etiqueta | Texto | Nombre seleccionado por el usuario. |
| color | Color | Representación visual en calendario. |
| descripcion | Texto | Información opcional. |
| activa | Booleano | Permite o impide su asignación a nuevas actividades, sin borrar vínculos existentes. |

## 6. Catálogo de ubicaciones

| Campo | Tipo lógico | Descripción |
| --- | --- | --- |
| id_ubicacion | Identificador (PK) | Identidad del lugar. |
| nombre_ubicacion | Texto | Nombre del lugar frecuente. |
| descripcion | Texto | Información opcional. |
| activa | Booleano | Disponibilidad de selección para nuevas actividades (propuesta). |

## 7. Reglas de integridad y conservación

| ID | Regla lógica | Estado |
| --- | --- | --- |
| DAT-01 | Cada actividad tiene una identidad única; duplicar genera un identificador nuevo. | Acordada |
| DAT-02 | Las referencias a etiquetas y ubicaciones de catálogo deben corresponder a registros existentes. | Propuesta técnica |
| DAT-03 | En una actividad pueden estar vacíos ambos campos de ubicación, pero no llenarse simultáneamente. | Propuesta de regla para sistema mixto |
| DAT-04 | La desactivación de una etiqueta mantiene las asociaciones históricas. | Acordada |
| DAT-05 | Los valores vigentes reemplazan los anteriores y el reporte de cambios se amplía; no se almacenan versiones. | Acordada |
| DAT-06 | La aplicación genera fecha de creación y última modificación. | Acordada |
| DAT-07 | Validar que fecha final no sea anterior a inicio y, cuando se defina el horario, que la combinación de fechas y horas sea coherente. | Propuesta técnica |
| DAT-08 | Evitar duplicados tipográficos en nombres de catálogo y conservar vínculos al renombrar. Definir el criterio de unicidad. | Propuesta técnica |

## 8. Historial y búsqueda

El historial registra texto generado por la aplicación, con fecha y hora de modificación, valores anteriores y nuevos de los campos cambiados y nota opcional del motivo. Ejemplo: «19/12/2026, 14:20. Se cambió la hora de inicio de 10:00 a 11:00. Motivo: cambio de disponibilidad». No se incorpora nota_cambios como columna separada.

La búsqueda consulta campos vigentes y puede buscar fragmentos en el historial. Dado que el historial es texto y no una colección de versiones estructuradas, no se garantiza reconstruir estados anteriores ni combinar con precisión sus atributos. Esta limitación es deliberada para simplificar el diseño.

## 9. Decisiones abiertas

| ID | Decisión pendiente |
| --- | --- |
| PD-01 | Confirmar la existencia de actividades sin hora y las combinaciones de hora de inicio/final permitidas. |
| PD-02 | Definir si etiqueta es obligatoria. |
| PD-03 | Definir niveles de prioridad; propuesta: baja, normal y alta, con normal por defecto. |
| PD-04 | Confirmar exclusión de las fechas reales al cierre del diseño. |
| PD-05 | Precisar restricciones, obligatoriedad, longitud de textos, unicidad de nombres de catálogo y política de eliminación o archivado de registros. |
| PD-06 | Validar el esquema lógico y, cuando corresponda, elegir tipos físicos, índices y tecnología de almacenamiento. |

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

Documentos relacionados: AG-VIS-01 (Visión y alcance) y AG-FUN-01 (Especificación funcional). Las referencias entre identificadores permiten rastrear objetivos, requisitos y datos. En revisiones posteriores se debe actualizar la versión y registrar los cambios aprobados.
