# Especificación de requisitos funcionales

**Proyecto:** agendITA  
**Identificador:** AG-FUN-01 · **Versión:** 0.5 · **Fecha:** 20/12/2026  
**Estado:** Reglas funcionales acordadas y consolidadas. Las convenciones operativas señaladas como propuestas deberán validarse antes de implementar. No autoriza iniciar programación.

## 1. Propósito y alcance

Especificar el comportamiento observable de agendITA, agenda personal móvil destinada a planificar actividades, conservar su información y recuperarlas mediante recuerdos parciales. AG-VIS-01 define el propósito; AG-DAT-01 define los datos; AG-UI-01 define su representación e interacción. Este documento es la referencia funcional. Se conservan los identificadores RF, RN y DAT anteriores para mantener la trazabilidad.

## 2. Requisitos funcionales

| ID | Objetivo | Requisito y resultado esperado |
|---|---|---|
| RF-01 | OBJ-01, OBJ-02 | Registrar actividades con captura flexible, valores iniciales y datos automáticos. |
| RF-02 | OBJ-01, OBJ-02 | Consultar la Agenda unificada, en vista semanal inicial y mensual alternativa, fechas seleccionadas y detalle de actividades. |
| RF-03 | OBJ-03 | Editar y reprogramar sin crear una nueva actividad ni perder sus cambios. |
| RF-04 | OBJ-02, OBJ-03 | Cambiar libremente entre pendiente, suspendida, completada y cancelada. |
| RF-05 | OBJ-01 | Duplicar una actividad de forma independiente, solicitando una fecha de inicio. |
| RF-06 | OBJ-02 | Archivar y restaurar cualquier actividad, sin perder información ni modificar su estatus. |
| RF-07 | OBJ-04 | Crear, modificar, desactivar, reactivar y eliminar etiquetas sin asociaciones; conservar referencias históricas. |
| RF-08 | OBJ-04 | Administrar el catálogo de ubicaciones con las mismas reglas que las etiquetas y permitir ubicación por texto libre. |
| RF-09 | OBJ-03 | Generar historial acumulativo con todos los cambios efectivos del registro de actividad. |
| RF-10 | OBJ-03 | Permitir una nota opcional de motivo por operación de modificación. |
| RF-11 | OBJ-02 | Mantener notas de actividad separadas de los motivos de cambio. |
| RF-12 | OBJ-05 | Buscar y filtrar mediante una o varias características, incluso solo una fecha, una hora o una palabra. |
| RF-13 | OBJ-05 | Ordenar por similitud, sin mostrar su índice; presentar lotes de 20 registros. |
| RF-14 | OBJ-05 | Tolerar errores tipográficos sin búsqueda semántica. |
| RF-15 | OBJ-05 | Buscar fragmentos del historial textual sin reconstruir versiones anteriores. |
| RF-16 | OBJ-05 | Combinar restricciones estrictas temporales (mes, año y día de semana) y alcance de archivo con criterios de similitud; compartir el motor entre búsqueda y filtros. |
| RF-17 | OBJ-02, OBJ-03 | Eliminar una actividad y su historial definitivamente solo tras introducir correctamente un texto aleatorio y confirmar. |
| RF-18 | OBJ-01 | Advertir coincidencias de horario sin impedir guardar. |
| RF-19 | OBJ-02, OBJ-03 | Exportar un respaldo manual completo y portátil de la información. |
| RF-20 | OBJ-02, OBJ-03 | Restaurar un respaldo válido por sustitución completa de la base local, sin fusionar datos y previa confirmación explícita; no aplicar cambios parciales ni perder datos por cancelación o fallo. |

## 3. Registro, validación y Agenda

- El nombre es obligatorio y no puede quedar vacío o contener solo espacios. Fecha de inicio: hoy o fecha seleccionada; fecha final: inicialmente igual a inicio. Ambas fechas son obligatorias.
- La hora de inicio y la hora final son opcionales de forma independiente. La fecha final no puede ser anterior a la de inicio. Si las fechas son iguales y ambas horas están definidas, la hora final no puede ser anterior a la de inicio.
- Etiqueta, ubicación, descripción y nota de actividad son opcionales. Si hay ubicación se elige catálogo o texto libre, no ambos. Prioridad: baja, normal (valor inicial), alta. Estatus inicial: pendiente; archivada: falso.
- Al crear, generar identificador, fecha de creación, última modificación e historial inicial. No solicitar datos automáticos ni fechas reales de ejecución. La creación desde Agenda utiliza la fecha seleccionada como inicio.
- Agenda abre en Semana con el día actual seleccionado. Permite alternar a Mes, navegar entre periodos y volver a Hoy. Una actividad de varios días se representa en todos los días que abarca (inclusive), pero es un único registro. Tocar una tarjeta abre el detalle.
- El acceso rápido de retrasadas es una consulta estricta de pendientes retrasadas no archivadas, sin limitarla a la fecha visible. No se ordena por similitud si no existen criterios ponderados.

## 4. Estatus, retraso y archivo

| Estatus | Significado |
|---|---|
| Pendiente | Actividad esperada, aún no completada. |
| Suspendida | Se detiene o pospone sin nueva programación definida. |
| Completada | Actividad realizada. |
| Cancelada | Se decidió no realizarla. |

**RN-01 — Retraso.** Es una condición calculada exclusivamente de actividades pendientes. Si existe hora final, se considera retrasada cuando el momento actual es posterior a fecha y hora final; sin hora final, cuando la fecha actual es posterior a la fecha final. No se guarda como estatus y no aplica a suspendidas, completadas o canceladas. Una archivada puede cumplir la condición lógica pero no aparece en el acceso rápido habitual.

Las transiciones entre los cuatro estatus son libres; un cambio efectivo se registra en el historial. Cualquier actividad puede archivarse o restaurarse, conservando estatus, notas, fechas y vínculos. Se excluyen las archivadas de Agenda por defecto; están disponibles en Ajustes > Archivadas y en las consultas que explícitamente las incluyan. El alcance de archivo es una restricción, no un factor de similitud. Eliminar es distinto de archivar o cancelar.

## 5. Duplicación, modificaciones y eliminación

**RN-02 — Duplicación.** Solicitar explícitamente una nueva fecha de inicio antes de guardar la copia. Proponer una fecha final que conserve la diferencia en días de la actividad original: fecha final nueva = fecha inicio nueva + (fecha final original − fecha inicio original). Permitir revisar y ajustar los datos antes de guardar.

| Campo o grupo | Regla |
|---|---|
| Nombre, descripción, etiqueta, ubicación y prioridad | Copiar. |
| Horas inicial y final | Copiar si están definidas; si estaban ausentes, conservar ausencia. |
| Fechas inicial y final | Pedir inicio y calcular final como se indicó; permitir edición. |
| ID, creación y última modificación | Generar valores nuevos. |
| Estatus y archivo | Pendiente; no archivada. |
| Nota de actividad | Vacía. |
| Historial | Nuevo reporte de creación; no copiar el historial previo. |

La actividad original no se modifica. Convención propuesta para conciliar duplicación con catálogos inactivos: si el elemento vinculado dejó de estar activo, señalarlo y permitir seleccionar otro activo o dejar el campo vacío (sin alterar la original).

**RN-03 — Historial.** Toda modificación efectiva de los campos del registro, incluidas notas, estatus, archivado y restauración, se registra con fecha y hora, valores anteriores y nuevos y una nota común opcional. Una operación que modifica varios campos genera un reporte con todos los cambios. No se registran como cambios adicionales la actualización automática de última modificación ni la ampliación del propio historial. Guardar sin modificaciones no altera los datos ni agrega historial. Consultar el reporte completo no permite editarlo, revertirlo ni reconstruir versiones.

Ejemplo: «19/12/2026, 14:35. Se cambió la fecha de inicio del 20/12/2026 al 22/12/2026. Se cambió la hora de inicio de 10:00 a 11:30. Motivo: cambio de disponibilidad».

**RN-04 — Eliminación.** Advertir que se perderán actividad, notas e historial; presentar texto aleatorio transitorio. Habilitar la confirmación solo al coincidir el texto introducido. Cancelar o equivocarse no modifica los datos. El texto no constituye autenticación y no se almacena. El formato exacto (el boceto usa cinco caracteres alfanuméricos en mayúsculas) es un detalle de interacción por concretar.

## 6. Catálogos

**RN-05 — Etiquetas y ubicaciones.**

| Operación | Regla |
|---|---|
| Crear | Nombre obligatorio y único en su catálogo, ignorando mayúsculas y espacios innecesarios. |
| Modificar | Mantener ID. Los cambios (nombre, color o descripción) se reflejan retroactivamente en todas las actividades vinculadas, sin confirmación reforzada. |
| Desactivar | No ofrecer para nuevas asignaciones; conservar todas las asociaciones existentes y permitir consulta. |
| Reactivar | Volver a ofrecer el elemento. |
| Eliminar | Permitir solo si no tiene ninguna actividad asociada, incluidas archivadas. En caso contrario se informa que debe conservarse o desactivarse. |

Las actividades previamente asignadas a un elemento inactivo pueden conservar la referencia cuando se editan, pero no elegir un nuevo elemento inactivo. Los cambios del catálogo no son modificaciones del registro individual de actividad y no agregan historiales individuales ni requieren crear nuevas versiones del catálogo.

La ubicación libre puede escribirse directamente. No se obliga a incorporarla al catálogo. No se añaden tablas ni columnas; AG-DAT-01 mantiene tres tablas y 26 campos.

## 7. Superposición horaria (RF-18)

**RN-06 — Advertencia no bloqueante.** Al registrar, editar/reprogramar o duplicar una actividad que se guardará pendiente y no archivada, comprobar otras actividades pendientes no archivadas, excluyendo su propio identificador cuando se edite. Si ambos registros tienen fecha y hora de inicio y de final definidas, comparar sus intervalos programados completos. Existe superposición si inicio A es anterior a final B e inicio B es anterior a final A. Convención operativa propuesta para intervalos de duración cero: no ocupan un intervalo, por lo que no generan aviso por sí solos. No se considera conflicto si un intervalo termina exactamente cuando el otro comienza. No inferir horas ausentes ni generar advertencia si faltan datos para determinar la superposición. 
   
Si se detecta al menos un conflicto, informar cuáles actividades coinciden y ofrecer editar la programación o guardar de todos modos. El segundo camino conserva el dato solicitado y procede con las demás reglas de guardado. No cambiar ninguna otra actividad. No se añade un campo de conflicto. Convención operativa: evaluar al guardar, después de validar los campos y antes de persistir. La alerta no aplica a consultas ni a cambios que dejan la actividad suspendida, cancelada o completada.

## 8. Recuperación de información

### 8.1 Entrada y restricciones

Agenda > Filtros y Buscar utilizan un motor común. Se admite búsqueda global con al menos un criterio; no se exige mes ni año. La selección de calendario y los accesos operativos (por ejemplo, retrasadas o archivadas) siguen siendo consultas estrictas predeterminadas, distintas de la búsqueda aproximada. No hay rangos de fechas/horas, selección múltiple de valores categóricos ni presentación de operadores lógicos al usuario.

| Tipo | Características | Regla |
|---|---|---|
| Estricto opcional | Mes, año, día de la semana | Aplicar antes de puntuar. Si se indican varios, deben cumplirse conjuntamente. |
| Estricto contextual | Alcance de archivo | No archivadas por defecto; incluir todas o solo archivadas si el usuario lo solicita. |
| Similitud temporal | Fecha de inicio/final, hora de inicio/final | Comparar independientemente, con función de cercanía. |
| Coincidencia categórica ponderada | Etiqueta, prioridad, estatus | Un valor por campo; coincidencia 1, diferencia 0. Etiqueta se compara por ID, incluyendo elementos históricos al buscar. |
| Similitud textual | Nombre, ubicación, descripción, nota de actividad e historial/motivo | Comparar palabras o fragmentos, con tolerancia a errores tipográficos. |

Convención propuesta de alcance temporal estricto: mes, año y día de semana deben corresponder a algún mismo día del intervalo calendario inclusivo de la actividad, no a días diferentes; no se duplica el resultado si abarca varios días. Elegir mes sin año permite buscar ese mes en años distintos. La fecha completa introducida independientemente conserva similitud temporal. No se incorporan fecha de creación o modificación como criterios de búsqueda en el alcance inicial.

Si no se introduce ningún criterio ni se invoca un acceso operativo, no lanzar una búsqueda global vacía y ofrecer completar algún criterio. Si solo hay restricciones estrictas, listar los registros correspondientes por fecha de inicio más reciente e ID como desempate.

### 8.2 Puntuación y pesos

La puntuación global es:

$$
S=100\frac{\sum_{i\in C}w_i s_i}{\sum_{i\in C}w_i}
$$

C contiene únicamente los criterios ponderados especificados; cada similitud está entre 0 y 1. Cuando el usuario omite una característica, su peso se excluye. Cuando exige una característica y una actividad carece de ese dato, su similitud parcial es cero y el peso permanece en el denominador. Las restricciones estrictas nunca forman parte de C. El índice no es una probabilidad, no se almacena y no se muestra.

| Característica | Peso (%) |
|---|---:|
| Fecha | 25 |
| Etiqueta | 20 |
| Nombre de actividad | 15 |
| Ubicación | 15 |
| Nota de actividad | 8 |
| Descripción | 5 |
| Hora | 5 |
| Historial / motivo | 3 |
| Prioridad | 2 |
| Estatus | 2 |
| **Total** | **100** |

Fecha: el peso 25 se asigna enteramente al único campo de fecha especificado, o se divide 12.5 y 12.5 si se especifican ambos. Hora: análogamente 5 o 2.5 y 2.5. Las otras características conservan su peso original. No se exige cumplir todos los criterios ponderados: una coincidencia parcial puede mantenerse y se ordena por su puntuación.

### 8.3 Similitud temporal

Para la distancia absoluta d entre el valor buscado y el registrado, se utiliza la probabilidad de dos colas de la normal estándar como función de cercanía:

$$
s_t(d)=2\left[1-\Phi\left(\frac{d}{\sigma}\right)\right],
$$

donde Φ es la función de distribución acumulada de la normal estándar. Los parámetros internos iniciales acordados son σ = 7 días para fechas y σ = 3 horas para horas. No se configuran por el usuario inicialmente; se calibrarán mediante casos de prueba. Para fechas, d es la diferencia absoluta en días. Para hora, se propone medir la diferencia entre horarios en horas por separado de la fecha; convención técnica propuesta: usar distancia circular de reloj (mínimo entre diferencia absoluta y 24 menos esa diferencia). Así 23:50 y 00:10 son horarios cercanos. Las fechas, si se indican, se puntúan independientemente. 

| Diferencia | Similitud aproximada (una desviación = 3 h o 7 días) |
|---|---:|
| 0 | 1.000 |
| 1 desviación | 0.317 |
| 2 desviaciones | 0.046 |
| 3 desviaciones | 0.0027 |

### 8.4 Similitud textual

Normalizar mayúsculas/minúsculas y acentos, separar palabras y comparar los fragmentos buscados con las palabras del texto almacenado. Una palabra exacta en un texto, independientemente de su longitud, tiene similitud 1. En una coincidencia aproximada se usa la distancia de Levenshtein L:

$$
s_{p}(q,t)=1-\frac{L(q,t)}{\max(|q|,|t|)}.
$$

Como convención operativa inicial, propuesta para pruebas: comparar cada palabra buscada con las palabras almacenadas y tomar la mejor similitud; promediar los resultados de las palabras buscadas. Se propone aceptar fragmentos por prefijo exacto de al menos tres caracteres, y tolerar hasta una edición en palabras buscadas de tres a cinco caracteres o dos ediciones si tienen seis o más; palabras de uno o dos caracteres requieren coincidencia exacta. Fuera de esos límites asignar cero; esos parámetros textuales son ajustables en pruebas y no equivalen a un umbral global. Los campos vacíos puntúan cero si se buscaron. Para la ubicación se compara el nombre vigente del catálogo o el texto libre, sin exigir que la ubicación esté catalogada. No se requiere búsqueda semántica.

Ejemplo: buscar exclusivamente «cena» en la descripción devuelve con similitud 1 «Cena familiar» y «Tuvimos una cena de trabajo», y con 0.75 la palabra «sena». Un texto sin coincidencias no recibe puntos. El historial se busca como texto acumulado, sin reconstruir versiones.

### 8.5 Orden y paginación

1. Aplicar restricciones estrictas.
2. Calcular S para cada candidato cuando existan criterios ponderados.
3. Excluir únicamente puntuaciones globales exactamente iguales a cero; no aplicar un umbral mínimo adicional.
4. Ordenar de mayor a menor S. En caso de empate, fecha de inicio descendente y, como criterio determinista final, ID descendente (convención de desempate).
5. Mostrar los primeros 20 resultados; permitir mostrar los siguientes 20 y sucesivos, sin perder la consulta. El límite es de presentación, no de recuperación. Los criterios estrictos solos muestran los registros de su alcance, sin calcular S.
6. Si no existen resultados, avisar y permitir cambiar los criterios. Al abrir el detalle y regresar se mantiene el estado de consulta.

## 9. Exportación y restauración de respaldos

RF-19 y RF-20 se incorporan como operaciones aprobadas. En Ajustes, el usuario debe poder elegir Exportar respaldo y Restaurar respaldo. No se requiere cuenta, servidor o conexión a Internet cuando se utilice un destino local.

- **Exportar:** generar una copia completa de las tres tablas, incluidas notas, historial, identidades, marcas de tiempo, catálogos y vínculos; permitir elegir destino o guardar el archivo fuera del almacenamiento exclusivo de la aplicación. Informar éxito o error; no modificar registros.
- **Restaurar:** permitir seleccionar un archivo, validarlo antes de modificar la base y recuperar toda la información compatible, incluida la conservación de asociaciones. Cancelar o fallar en la operación no debe producir cambios parciales.
- **Política aprobada:** restaurar reemplaza la base local completa por el respaldo válido, sin fusionar datos ni resolver duplicados. Incluye las tres tablas y sus relaciones; conserva los identificadores y datos del respaldo, sin añadir eventos de edición a las actividades restauradas. Si hay información local (actividades o catálogos), se advierte expresamente que será sustituida y se requiere confirmación explícita. Si está vacía, se solicita confirmación simple de la restauración.
- **Prevención de pérdida:** hasta confirmar y completar satisfactoriamente la restauración, conservar un estado previo íntegro y recuperable. Cancelación, archivo inválido o fallo no alteran la información local; no se anuncia éxito antes de verificarlo. El mecanismo se determinará en arquitectura.
- **Convención de interacción propuesta:** cuando ya existan datos, reforzar la confirmación mediante un texto aleatorio transitorio que el usuario transcriba correctamente, igual al candado de UI-24, antes de habilitar «Sustituir y restaurar». Esta modalidad concreta no está todavía aprobada; la confirmación explícita sí.

Las condiciones no funcionales de conservación, privacidad, integridad, formato compatible y protección del archivo se especifican en AG-RNF-01. El formato físico se definirá en arquitectura. Las operaciones se representan en UI-26 y UI-27, con accesos en UI-12, y en DF-11 y DF-12.

## 10. Verificación y seguimiento

Las reglas funcionales principales están acordadas. Las convenciones operativas propuestas en RN-02, RN-06 y §§ 8.1, 8.3 y 8.4 no se consideran decisiones aprobadas independientemente; se identifican para validarlas con ejemplos antes de implementar. La condición de conflicto RF-18 es aceptada. Los límites de texto, formato específico de código de eliminación, particularidades de los selectores, formatos físicos de datos y rendimiento se definen en interacción, arquitectura y pruebas. No se han incorporado cuentas, sincronización ni recurrencia automática.

## 11. Control documental

| Versión | Fecha | Descripción |
|---|---|---|
| 0.1 | 18/12/2026 | Primera especificación. |
| 0.2 | 18/12/2026 | Captura flexible, prioridades, eliminación protegida. |
| 0.3 | 19/12/2026 | Consolidación de reglas de retraso, copia, historial, catálogo, archivado, recuperación y RF-18 superposición horaria. |
| 0.4 | 20/12/2026 | Se incorporan RF-19 y RF-20: exportar y restaurar respaldo. Política específica de sustitución y confirmación pendiente. |
| 0.5 | 20/12/2026 | Política aprobada de sustitución completa, sin fusión, con confirmación explícita y conservación de datos ante fallos. |

Relacionados: AG-VIS-01, AG-DAT-01, AG-UI-01, AG-FLU-01 y AG-RNF-01. Las siguientes etapas son validar las convenciones pendientes, arquitectura y plan de pruebas.
