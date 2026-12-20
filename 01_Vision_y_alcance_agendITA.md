# Visión y alcance del producto

**Proyecto:** agendITA

*agendITA — Agenda personal móvil*

**Identificador:** AG-VIS-01 **Versión:** 0.4 **Fecha:** 20/12/2026

**Estado:** Alcance funcional consolidado. No autoriza iniciar programación.

## 1. Propósito

Diseñar agendITA, una agenda personal móvil que permita planificar actividades futuras, conservar un registro de las actividades realizadas y recuperar información a partir de sus características, incluso cuando el usuario recuerde solo una parte de ellas.

## 2. Problema y oportunidad

El usuario necesita resolver dos problemas: organizar su tiempo y documentar su vida cotidiana. Una agenda centrada exclusivamente en compromisos futuros pierde parte de su valor cuando el usuario desea conocer qué hizo meses o años atrás, dónde ocurrió y qué observaciones registró. La aplicación deberá servir tanto para planificar como para consultar su memoria de actividades.

## 3. Usuario y contexto

Usuario principal: persona que organiza sus actividades personales y profesionales. El proyecto se concibe como aplicación móvil. Android será la primera plataforma de destino, contemplando iOS a futuro. La aplicación operará localmente sin Internet; no se incorporan cuentas, sincronización ni usuarios múltiples al alcance actual. La tecnología de implementación y distribución se concretarán posteriormente. El nombre agendITA alude al Instituto Tecnológico de Aguascalientes (ITA) y al diminutivo cariñoso «agendita».

## 4. Objetivos específicos

| ID | Objetivo |
| --- | --- |
| OBJ-01 | Organizar el tiempo mediante la programación de actividades en un calendario. |
| OBJ-02 | Conservar información de las actividades programadas y realizadas, incluidas las observaciones. |
| OBJ-03 | Modificar o reprogramar una actividad sin crear innecesariamente otra ni perder el rastro de los cambios. |
| OBJ-04 | Clasificar actividades y facilitar la captura uniforme de etiquetas y ubicaciones frecuentes. |
| OBJ-05 | Recuperar actividades por características combinadas y por similitud, tolerando recuerdos incompletos y errores tipográficos. |

## 5. Alcance funcional acordado

- Registro, modificación, consulta y duplicación de actividades independientes.
- Agenda unificada con vistas semanal (inicial) y mensual; selección de días, consultas de actividades y acceso directo a retrasadas.
- Estatus de pendiente, suspendida, completada o cancelada; condición de retraso calculada.
- Catálogo personalizable de etiquetas y sistema mixto de captura de ubicaciones.
- Historial textual de cambios, con fecha, hora y motivo opcional.
- Recuperación por múltiples características, restricciones estrictas cuando se indiquen mes, año o día de semana, y orden por similitud para los demás criterios; una lista muestra inicialmente veinte resultados.
- Advertencia no bloqueante de superposición de horarios en actividades pendientes no archivadas.
- Archivado de actividades para conservar información sin necesidad de eliminarla.
- Eliminación definitiva de actividades mediante una confirmación reforzada con texto aleatorio para evitar eliminaciones accidentales.
- Exportación y restauración manual de respaldos completos para conservar los datos y facilitar la recuperación al cambiar de dispositivo.

## 6. Límites y criterios de diseño

- No se pretende medir la productividad personal, gestionar proyectos complejos o evaluar el desempeño del usuario.
- No se contemplan subtareas dependientes ni relaciones padre-hijo.
- La duplicación de actividades se abordará antes que un sistema de recurrencia automática; este último no forma parte del alcance acordado actual.
- No se requiere búsqueda semántica por inteligencia artificial ni mostrar al usuario la puntuación interna de similitud.
- El usuario puede registrar una actividad con la mínima información necesaria y enriquecerla posteriormente. Los horarios y etiquetas son opcionales; la prioridad tiene un valor predeterminado.
- Se evitará presentar datos calculados que no aporten valor suficiente (por ejemplo, duración y tiempo restante).
- La interfaz se documenta en AG-UI-01 y los requisitos no funcionales en AG-RNF-01. Arquitectura técnica y pruebas se concretarán antes de implementar.

## 7. Criterios de éxito del producto

Propuestos para validar el alcance, sin constituir aún pruebas formales: el usuario puede programar una actividad futura; registrar su realización y observaciones; reprogramarla manteniendo el historial; y encontrar una actividad anterior con datos incompletos sin revisar manualmente todo el calendario.

### Control documental

| Versión | Fecha | Descripción |
| --- | --- | --- |
| 0.1 | 18/12/2026 | Primera consolidación de acuerdos y propuestas; pendiente de validación integral. |
| 0.2 | 18/12/2026 | Ajuste del contexto del producto, registro flexible y eliminación con confirmación reforzada. |
| 0.3 | 19/12/2026 | Alcance móvil, Agenda unificada y consolidación de recuperación, catálogos y advertencia horaria. |
| 0.4 | 20/12/2026 | Android inicial, operación local sin Internet y respaldo/restauración manual. |

Documentos relacionados: AG-DAT-01 (Diseño lógico de datos) AG-FUN-01 (Especificación funcional) y AG-UI-01 (Diseño de interfaz e interacción). Las referencias entre identificadores permiten rastrear objetivos, requisitos y datos. En revisiones posteriores se debe actualizar la versión y registrar los cambios aprobados.
