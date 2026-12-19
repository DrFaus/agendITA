# Especificación de requisitos funcionales

**Proyecto:** agendITA

*Comportamiento del sistema y reglas de negocio*

**Identificador:** AG-FUN-01 **Versión:** 0.2 **Fecha:** 18/12/2026

**Estado:** Borrador de trabajo; no autoriza iniciar programación.

## 1. Propósito

Consolidar qué debe hacer agendITA y las reglas discutidas hasta hoy. “Acordado” identifica el comportamiento aceptado; “Propuesto” identifica una solución todavía sujeta a revisión. Los criterios de aceptación son preliminares y describen resultados observables, no pruebas implementadas.

## 2. Requisitos de gestión de actividades

| ID / objetivo | Requisito y resultado esperado | Estado |
| --- | --- | --- |
| RF-01; OBJ-01, 02 | Registrar una actividad con sus características, permitiendo aceptar fechas y prioridad predeterminadas y omitir horarios, etiqueta, ubicación, descripción y notas. El sistema asigna identidad, fecha de creación y última modificación automáticamente. Resultado: la actividad queda disponible para consulta. | Acordado |
| RF-02; OBJ-01, 02 | Consultar las actividades en calendario y consultar sus detalles. El día de la semana, mes y año se obtienen de las fechas. Resultado: identificar y revisar actividades programadas o realizadas. | Acordado |
| RF-03; OBJ-03 | Modificar/reprogramar una actividad existente sin crear un registro nuevo. Resultado: conserva la identidad, actualiza datos vigentes e historial. | Acordado |
| RF-04; OBJ-02, 03 | Actualizar el estatus a pendiente, suspendida, completada o cancelada. Resultado: se refleja el nuevo estado sin eliminar el registro. | Acordado |
| RF-05; OBJ-01 | Duplicar una actividad como registro independiente. Resultado: el usuario puede editar la copia sin alterar la original. | Acordado; detalles pendientes |
| RF-06; OBJ-02 | Archivar una actividad sin borrar su información. Resultado: permanece recuperable; filtros y política de desarchivado pendientes. | Acordado en concepto |
| RF-17; OBJ-02, 03 | Eliminar definitivamente una actividad y su historial solo tras una confirmación reforzada: la aplicación muestra un texto aleatorio y el usuario debe introducirlo correctamente. Sin coincidencia o al cancelar, los datos permanecen intactos. | Acordado |

### Registro flexible y confirmación de eliminación

- El nombre de tarea es el dato mínimo de captura si se aceptan los demás valores iniciales. La fecha de inicio se inicializa con la fecha actual o seleccionada y la fecha final con la de inicio. La prioridad admite baja, normal y alta; normal es el valor inicial.
- Las horas de inicio y final son opcionales de manera independiente. La etiqueta es opcional. No se capturan fechas ni horas reales adicionales.
- La eliminación definitiva se distingue de cancelar y archivar. La confirmación requiere introducir el texto aleatorio presentado por el sistema; se debe advertir que la actividad y su historial se eliminarán. El formato y longitud del texto, la presentación y los demás detalles de interacción se precisarán posteriormente. El texto no constituye un mecanismo de autenticación.

## 3. Catálogos y documentación de cambios

| ID / objetivo | Requisito y resultado esperado | Estado |
| --- | --- | --- |
| RF-07; OBJ-04 | Administrar etiquetas personalizables y seleccionarlas de un catálogo. Las etiquetas desactivadas no se asignan a nuevas actividades, pero sus vínculos históricos permanecen. | Acordado |
| RF-08; OBJ-04 | Registrar una ubicación por texto libre o seleccionarla del catálogo opcional de lugares frecuentes. El buscador considera ambas fuentes. | Acordado |
| RF-09; OBJ-03 | Generar un historial de cambios acumulativo. Al guardar una modificación, se registra qué cambió y los valores anteriores y nuevos, sin mantener versiones completas. | Acordado |
| RF-10; OBJ-03 | Permitir una nota opcional que explique una modificación. Propuesta: incorporarla al mismo reporte fechado y agrupar los cambios de una sola operación. | Acordado en concepto |
| RF-11; OBJ-02 | Mantener notas de actividad separadas del historial para documentar observaciones del usuario. | Acordado |

## 4. Reglas de estatus y duplicación

| Estatus | Significado |
| --- | --- |
| Pendiente | Actividad esperada, aún no completada. |
| Suspendida | Su realización se detiene o pospone sin nueva programación definida. |
| Completada | Actividad realizada. |
| Cancelada | Se decidió no realizarla. |

RN-01 (acordada en concepto): «retrasada» es una condición calculada, no un quinto estatus almacenado. Propuesta: se aplica a una actividad pendiente si ya pasó su final programado. Pendiente precisar su cálculo para actividades sin hora. No se contemplan “próxima”, “vencida” ni “en progreso”.

RN-02 (propuesta): al duplicar, pedir una nueva fecha de inicio, conservar horarios y demás datos descriptivos y ajustar la fecha final según la extensión temporal original. Generar identidad y marcas de tiempo nuevas; restablecer estatus a pendiente y archivada a no; no copiar nota de actividad ni historial. Confirmar todas estas reglas en la siguiente etapa.

## 5. Recuperación de información

| ID / objetivo | Requisito y resultado esperado | Estado |
| --- | --- | --- |
| RF-12; OBJ-05 | Buscar por una o varias características de la actividad, incluso si se recuerda solo la hora, fecha, etiqueta, ubicación o texto de una nota. | Acordado |
| RF-13; OBJ-05 | Ordenar los resultados de mayor a menor similitud. No mostrar el índice numérico al usuario. | Acordado |
| RF-14; OBJ-05 | Tolerar errores tipográficos en campos textuales sin requerir búsqueda por significado. | Acordado |
| RF-15; OBJ-05 | Consultar información del historial como texto adicional; no reconstruir versiones anteriores automáticamente. | Acordado en concepto |
| RF-16; OBJ-05 | Aplicar estatus, prioridad y archivada como filtros estrictos cuando se soliciten. | Propuesto |

## 6. Criterios de búsqueda considerados

| Características | Comportamiento conceptual |
| --- | --- |
| Fecha y hora | Búsqueda independiente por fecha u hora; proximidad en la modalidad de similitud. |
| Día de semana, mes, año | Obtenidos de las fechas; permiten recordar información temporal parcial. |
| Etiqueta | Coincidencia por identificador de catálogo. |
| Nombre, descripción, nota de actividad | Coincidencia de palabras o fragmentos, con tolerancia a errores tipográficos. |
| Ubicación | Comparar ubicación del catálogo o texto libre. |
| Historial de cambios | Buscar palabras o fragmentos, incluida la nota de motivo. |
| Estatus, prioridad, archivada | Filtros estrictos propuestos. |
| Creación y última modificación | Posibles criterios adicionales; falta definir pertinencia. |

La incorporación de intervalos, una modalidad exacta adicional y selección de varios valores se mantiene como propuesta por revisar; la prioridad es una búsqueda sencilla y útil, no acumular opciones.

## 7. Modelo conceptual de similitud

La puntuación interna combina similitudes parciales con pesos diferenciados. Si el usuario solo proporciona ciertos criterios, se normaliza sobre esos criterios para evitar penalizar campos omitidos. La fecha tiene la mayor ponderación, seguida de etiqueta.

Propuesta matemática: S = 100 × (∑ wᵢ sᵢ) / (∑ wᵢ), para los criterios especificados. wᵢ es el peso de la característica y sᵢ su similitud entre 0 y 1. La puntuación no es una probabilidad y no se almacena ni se muestra al usuario.

| Característica | Peso inicial (%) | Método propuesto |
| --- | --- | --- |
| Fecha | 25 | Proximidad temporal |
| Etiqueta | 20 | Coincidencia de identificador |
| Nombre | 15 | Similitud textual |
| Ubicación | 15 | Identificador o similitud textual |
| Nota de actividad | 10 | Palabras o fragmentos |
| Descripción | 5 | Palabras o fragmentos |
| Hora | 5 | Diferencia en minutos |
| Historial / nota de cambio | 5 | Palabras o fragmentos |

Los pesos son ilustrativos, no calibrados. Para la fecha se propuso s = 2^(-d/h) (d = diferencia absoluta en días, h = distancia para reducir similitud a la mitad). Para hora queda pendiente su función de proximidad. Para texto se propone normalización de mayúsculas y acentos y distancia de edición (por ejemplo, Levenshtein) aplicada a palabras o fragmentos, no a notas enteras.

Ejemplo de aceptación preliminar: si el usuario busca “reunión”, “Salón A” y “acuerdos”, deben aparecer primero las actividades que mejor coincidan con esos recuerdos, incluso si existe una variante tipográfica. El orden puede cambiar al agregar fecha o etiqueta.

## 8. Reglas de funcionamiento pendientes

| ID | Definición a resolver |
| --- | --- |
| PF-01 | Precisar validaciones y comportamiento temporal asociados a las horas opcionales. Campos obligatorios y horarios independientes ya definidos en AG-DAT-01. |
| PF-02 | Resuelta: etiqueta opcional; prioridad baja, normal y alta (normal por defecto). |
| PF-03 | Definir qué cambios se reportan, formato del historial, edición de notas y comportamiento del archivado/desarchivado; concretar la interacción de confirmación reforzada para eliminar. |
| PF-04 | Confirmar nueva fecha de inicio obligatoria al duplicar; datos que se copian, reinician y ajustan. |
| PF-05 | Definir gestión de catálogos, manejo de nombres duplicados, ubicaciones libres e inactividad de registros. |
| PF-06 | Fijar regla de retraso cuando no exista hora de finalización y transiciones de estado permitidas. |
| PF-07 | Cerrar criterios de búsqueda, pesos, funciones, tratamiento de valores ausentes, empates, criterios estrictos, umbral de resultados y búsqueda del historial. |
| PF-08 | Resuelta: no se incorporan fechas reales de ejecución. |

## 9. Etapas posteriores

Completar las reglas funcionales a partir del modelo lógico de datos consolidado; elaborar diagramas de flujo; diseñar interfaces; definir arquitectura del software; validar requisitos y diseño en conjunto. Solo después iniciar programación y pruebas. Las características no funcionales (portabilidad, rendimiento, privacidad, respaldo y recuperación) requieren definición propia; no existen compromisos técnicos aprobados todavía.

### Control documental

| Versión | Fecha | Descripción |
| --- | --- | --- |
| 0.1 | 18/12/2026 | Primera consolidación de acuerdos y propuestas; pendiente de validación integral. |
| 0.2 | 18/12/2026 | Registro flexible, prioridades, exclusión de fechas reales y requisito RF-17 de eliminación definitiva protegida. |

Documentos relacionados: AG-VIS-01 (Visión y alcance) y AG-DAT-01 (Diseño lógico de datos). Las referencias entre identificadores permiten rastrear objetivos, requisitos y datos. En revisiones posteriores se debe actualizar la versión y registrar los cambios aprobados.
