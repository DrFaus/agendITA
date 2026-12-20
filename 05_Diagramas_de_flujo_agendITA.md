# Diagramas de flujo de agendITA

**Proyecto:** agendITA  
**Identificador:** AG-FLU-01 · **Versión:** 0.2 · **Fecha:** 20/12/2026  
**Estado:** Propuesta de flujos para revisión; no autoriza iniciar la programación.

## 1. Propósito

Representar las operaciones principales, sus decisiones, retornos, condiciones de salida y efectos sobre la información. Los diagramas son independientes del lenguaje de programación, motor de base de datos y framework de interfaz.

Referencias de diseño: AG-VIS-01 v0.4, AG-DAT-01 v0.3, AG-FUN-01 v0.5, AG-UI-01 v0.5 y AG-RNF-01 v0.2. AG-FUN-01 es la fuente de verdad de las reglas de negocio; este documento traduce esas reglas a secuencias observables. No introduce nuevas funcionalidades ni prescribe arquitectura técnica.

Convenciones:
- Óvalo: inicio o final.
- Rectángulo: acción o proceso.
- Rombo: decisión con alternativas identificadas.
- Rectángulo de doble borde: subproceso reutilizable, identificado por su código DF.
- Las flechas que regresan a un formulario mantienen sus datos temporales; cancelar no modifica la actividad original.
- Los flujos se expresan en Mermaid para visualizarlos directamente en GitHub.

## 2. Inventario y trazabilidad

| ID | Flujo | Requisitos principales | Interfaces relacionadas |
|---|---|---|---|
| DF-01 | Inicio, navegación y consulta de Agenda | RF-01, RF-02, RF-06, RF-12, RF-16, RF-19, RF-20 | UI-01, UI-02, UI-06, UI-09, UI-11, UI-12, UI-17, UI-19, UI-26, UI-27 |
| DF-02 | Preparar nueva actividad, edición o duplicación | RF-01, RF-03, RF-05, RF-11 | UI-04, UI-05, UI-06, UI-07, UI-08, UI-23 |
| DF-03 | Validar y guardar actividad | RF-01, RF-03, RF-05, RF-09, RF-10, RF-11, RF-18 | UI-04, UI-05, UI-07, UI-08, UI-21, UI-25 |
| DF-04 | Detectar y advertir conflicto horario | RF-18 | UI-25 |
| DF-05 | Determinar condición de retraso | RF-02, RF-04, RF-16 | UI-01, UI-02, UI-06, UI-11 |
| DF-06 | Cambiar estatus, archivar y restaurar | RF-04, RF-06, RF-09, RF-10 | UI-06, UI-17, UI-18, UI-20, UI-21, UI-22 |
| DF-07 | Eliminar definitivamente actividad | RF-17 | UI-06, UI-24 |
| DF-08 | Administrar etiquetas y ubicaciones | RF-07, RF-08 | UI-12, UI-13, UI-14, UI-15, UI-16 |
| DF-09 | Buscar, filtrar, ordenar y paginar | RF-02, RF-06, RF-12, RF-13, RF-14, RF-15, RF-16 | UI-09, UI-10, UI-11, UI-17, UI-19 |
| DF-10 | Calcular similitud de una actividad | RF-12, RF-13, RF-14, RF-15, RF-16 | UI-09, UI-10, UI-11, UI-19 (el índice permanece oculto) |
| DF-11 | Exportar respaldo completo | RF-19, RNF-05, RNF-07 | UI-12, UI-26 |
| DF-12 | Restaurar respaldo por sustitución | RF-20, RNF-06, RNF-07 | UI-12, UI-27 |

## 3. DF-01 — Inicio, navegación y consulta de Agenda

**Objetivo:** representar los tres destinos principales y sus accesos a las operaciones comunes.

**Entrada:** inicio de la aplicación. **Salida:** consulta o ejecución del flujo elegido; al terminar, regresar al contexto de origen.

```mermaid
flowchart TD
    A(["Abrir agendITA"]) --> B["Agenda semanal: día actual seleccionado"]
    B --> C{"¿Qué desea hacer el usuario?"}
    C -->|Cambiar día o periodo| D["Seleccionar día, Semana, Mes o Hoy"]
    D --> E["Mostrar actividades no archivadas del día; representar las de varios días en cada fecha abarcada"]
    E --> C
    C -->|Nueva actividad| F[["DF-02: preparar actividad según modalidad"]]
    C -->|Tocar actividad| G["Mostrar detalle de actividad e historial si se solicita"]
    G --> H{"¿Acción en detalle?"}
    H -->|Editar o duplicar| F
    H -->|Estatus o archivo| I[["DF-06: cambiar estatus o archivo"]]
    H -->|Eliminar| J[["DF-07: eliminación reforzada"]]
    H -->|Volver| C
    C -->|Filtros o Buscar| K[["DF-09: consulta por criterios"]]
    C -->|Retrasadas| L[["DF-09: consulta estricta de retrasadas no archivadas"]]
    C -->|Ajustes| M{"¿Qué administrar?"}
    M -->|Etiquetas o ubicaciones| N[["DF-08: catálogo"]]
    M -->|Archivadas| O[["DF-09: consulta de archivadas"]]
    M -->|Exportar respaldo| Q[["DF-11: exportar"]]
    M -->|Restaurar respaldo| R[["DF-12: restaurar"]]
    M -->|Volver| C
    F --> P["Regresar al contexto de origen"]
    I --> P
    J --> P
    K --> P
    L --> P
    N --> P
    O --> P
    Q --> P
    R --> P
    P --> Z(["Continuar en la aplicación"])
```

No existe una sección independiente de Calendario. Semana y Mes son variantes de Agenda. La consulta desde el día seleccionado es exacta por pertenencia a esa fecha; los filtros y Buscar comparten el motor de recuperación. Las actividades archivadas se excluyen de Agenda por defecto.

## 4. DF-02 — Preparar nueva actividad, edición o duplicación

**Objetivo:** reutilizar el formulario, diferenciando la identidad y los valores iniciales de cada modalidad.

**Entrada:** operación elegida y, si corresponde, actividad original. **Salida:** datos preparados para validación o cancelación sin cambios.

```mermaid
flowchart TD
    A(["Abrir formulario de actividad"]) --> B{"¿Modalidad?"}
    B -->|Nueva| C["Inicializar fecha de inicio con Hoy o fecha seleccionada; fecha final igual; prioridad normal"]
    B -->|Editar| D["Cargar valores vigentes y conservar identificador"]
    B -->|Duplicar| E["Copiar datos y horarios; reiniciar estatus a pendiente, archivo a no y notas e historial"]
    E --> F["Solicitar fecha de inicio explícita"]
    F --> G{"¿Fecha de inicio indicada?"}
    G -->|No| H{"¿Cancelar?"}
    H -->|Sí| Z(["Final: sin cambios"])
    H -->|No| F
    G -->|Sí| I["Proponer fecha final conservando diferencia de días del original"]
    I --> J{"¿Hay catálogo copiado inactivo?"}
    J -->|Sí| K["Avisar; seleccionar elemento activo o dejarlo vacío"]
    J -->|No| L["Mostrar formulario revisable"]
    K --> L
    C --> L
    D --> L
    L --> M{"¿Qué hace el usuario?"}
    M -->|Editar campos| L
    M -->|Guardar| N[["DF-03: validar y guardar"]]
    M -->|Salir| O{"¿Cambios sin guardar?"}
    O -->|No| Z
    O -->|Sí| P{"¿Descartar cambios?"}
    P -->|No| L
    P -->|Sí| Z
    N -->|Volver a edición| L
    N -->|Guardado o sin cambios| Y(["Final: regresar a la consulta"])
```

- La creación o duplicación genera un ID nuevo únicamente al guardar satisfactoriamente. Editar conserva el ID de la actividad.
- En la duplicación, conservar nombre, descripción, etiqueta, ubicación, prioridad y horas definidas; no copiar nota de actividad ni historial. La fecha final se propone a partir de la duración en días, pero puede ajustarse.
- La rama de catálogo inactivo en duplicación representa la convención operativa propuesta en RN-02, pendiente de validación. No afecta a la actividad original.
- En edición puede conservarse un vínculo inactivo ya existente; no se asignan nuevos elementos inactivos.

## 5. DF-03 — Validar y guardar actividad

**Objetivo:** centralizar las reglas de validación, advertencia, persistencia e historial para creación, edición y duplicación.

**Entrada:** datos preparados por DF-02. **Salida:** registro guardado, sin cambios efectivos o retorno al formulario.

```mermaid
flowchart TD
    A(["Solicitar guardado"]) --> B{"¿Datos válidos?"}
    B -->|No| C["Mostrar errores sin modificar la base de datos"]
    C --> R(["Regresar al formulario"])
    B -->|Sí| D{"¿Edición sin cambios efectivos?"}
    D -->|Sí| E(["Final: no alterar datos ni historial"])
    D -->|No| F[["DF-04: comprobar superposición"]]
    F -->|Editar horario| R
    F -->|Continuar| G{"¿Crear o duplicar?"}
    G -->|Sí| H["Preparar ID nuevo, marcas de tiempo e historial de creación"]
    G -->|No, editar| I["Identificar todos los campos modificados y solicitar motivo opcional"]
    I --> J{"¿Confirmar guardado?"}
    J -->|No| R
    J -->|Sí| K["Preparar valores nuevos, último cambio y reporte acumulativo"]
    H --> L["Guardar registro y su historial como una operación única"]
    K --> L
    L --> M{"¿Guardado exitoso?"}
    M -->|No| N["Informar error; conservar datos previos y formulario"]
    N --> R
    M -->|Sí| O["Actualizar las vistas que consulten el registro"]
    O --> Z(["Final: actividad guardada"])
```

**Validaciones mínimas:** nombre no vacío; inicio y final obligatorios; fecha final no anterior a inicio; si ambas horas están definidas el mismo día, hora final no anterior a inicio; prioridad y estatus válidos; ubicación de catálogo o libre, no ambas; referencias existentes y disponibilidad según RF-07/RF-08. Horas y demás datos opcionales pueden quedar vacíos.

El reporte de una edición incluye los valores anteriores y nuevos, fecha y hora de la modificación y el motivo común opcional. No se añade un reporte para un guardado sin cambios. La creación o duplicación inicia un historial nuevo. El diagrama propone guardar datos e historial como unidad lógica indivisible y conservar el formulario ante errores; el mecanismo técnico se decidirá en arquitectura.

## 6. DF-04 — Detectar y advertir conflicto horario

**Objetivo:** advertir coincidencias sin bloquear la operación solicitada.

**Entrada:** actividad válida por guardar. **Salida:** continuar el guardado o editar horario. No modifica datos.

```mermaid
flowchart TD
    A(["Actividad validada"]) --> B{"¿Será pendiente y no archivada?"}
    B -->|No| Z(["Continuar guardado"])
    B -->|Sí| C{"¿Inicio y final tienen fecha y hora?"}
    C -->|No| Z
    C -->|Sí| D["Consultar otras actividades pendientes no archivadas; excluir propio ID solo en edición"]
    D --> E["Conservar candidatas con inicio y final completos"]
    E --> F["Comparar intervalos completos de fecha y hora"]
    F --> G{"¿Existe alguna superposición real?"}
    G -->|No| Z
    G -->|Sí| H["Mostrar actividades y horarios coincidentes"]
    H --> I{"¿Qué decide el usuario?"}
    I -->|Guardar de todos modos| Z
    I -->|Editar horario| J(["Regresar al formulario sin escribir datos"])
```

Condición: inicio de A anterior a final de B e inicio de B anterior a final de A. Si un intervalo termina exactamente cuando el otro comienza, no hay conflicto. No se inventan horas ausentes. La convención propuesta para intervalos de duración cero (no ocupan un intervalo) se mantiene pendiente de validación en RN-06. Al duplicar se consulta también la actividad original, pues la copia tendrá otra identidad; al editar se excluye exclusivamente el propio ID. Las demás actividades permanecen intactas aunque el usuario confirme la coincidencia.

## 7. DF-05 — Determinar condición de retraso

**Objetivo:** calcular la condición de retrasada sin almacenar un estatus adicional.

**Entrada:** registro vigente y fecha/hora actual. **Salida:** verdadero o falso; se recalcula al consultar.

```mermaid
flowchart TD
    A(["Evaluar retraso"]) --> B{"¿Estatus pendiente?"}
    B -->|No| N(["No retrasada"])
    B -->|Sí| C{"¿Hora final definida?"}
    C -->|Sí| D{"¿Momento actual posterior a fecha y hora final?"}
    C -->|No| E{"¿Fecha actual posterior a fecha final?"}
    D -->|Sí| S(["Retrasada"])
    D -->|No| N
    E -->|Sí| S
    E -->|No| N
```

Se aplica RN-01. Una suspendida, completada o cancelada no es retrasada. El acceso rápido de Agenda restringe además a no archivadas, sin limitar la fecha de consulta. La propia actividad puede cumplir la condición temporal aun estando archivada, pero no aparece en dicho acceso rápido. No se genera historial por el paso automático del tiempo.

## 8. DF-06 — Cambiar estatus, archivar y restaurar

**Objetivo:** aplicar cambios reversibles sin perder historial ni alterar innecesariamente otros datos.

**Entrada:** actividad existente desde el detalle. **Salida:** actualización efectiva con historial o retorno sin cambios.

```mermaid
flowchart TD
    A(["Abrir detalle de actividad"]) --> B{"¿Operación?"}
    B -->|Cambiar estatus| C["Seleccionar libremente uno de los cuatro estatus"]
    B -->|Archivar| D["Proponer marca archivada = sí; conservar estatus"]
    B -->|Restaurar| E["Proponer marca archivada = no; conservar estatus"]
    C --> F{"¿Existe cambio efectivo?"}
    D --> F
    E --> F
    F -->|No| Z(["Final: registro intacto"])
    F -->|Sí| G["Mostrar confirmación de la operación y admitir motivo opcional"]
    G --> H{"¿Confirmar?"}
    H -->|No| Z
    H -->|Sí| I["Preparar nuevo valor y reporte con fecha, hora, valor anterior y nuevo"]
    I --> J["Guardar cambio, última modificación e historial"]
    J --> K{"¿Guardado exitoso?"}
    K -->|No| L["Informar error sin aplicar cambios parciales"]
    L --> Z
    K -->|Sí| M["Actualizar detalle y alcance de consultas"]
    M --> Y(["Final: actividad actualizada"])
```

Los cuatro estatus son pendiente, suspendida, completada y cancelada. Se admite archivar cualquiera de ellos. La interfaz de estatus es UI-20; la de archivo/restauración, UI-22. Aunque la nota de motivo no es obligatoria, debe poder asociarse a la modificación. El momento visual exacto de captura del motivo en operaciones directas y el tratamiento técnico de errores quedan sujetos a validación de interfaz y arquitectura. No se elimina la actividad al cancelarla o archivarla.

## 9. DF-07 — Eliminar definitivamente una actividad

**Objetivo:** impedir una eliminación accidental mediante la confirmación reforzada acordada.

**Entrada:** actividad existente. **Salida:** eliminación efectiva o retorno sin cambios.

```mermaid
flowchart TD
    A(["Solicitar eliminar actividad"]) --> B["Advertir pérdida irreversible de actividad, notas e historial"]
    B --> C["Generar y mostrar texto aleatorio transitorio"]
    C --> D{"¿Cancelar?"}
    D -->|Sí| Z(["Final: actividad intacta"])
    D -->|No| E["Introducir texto"]
    E --> F{"¿Coincide con el texto mostrado?"}
    F -->|No| G["Mantener eliminación deshabilitada"]
    G --> D
    F -->|Sí| H["Habilitar botón Eliminar actividad"]
    H --> I{"¿Confirmación explícita?"}
    I -->|Cancelar| Z
    I -->|Cambiar texto| E
    I -->|Eliminar| J["Eliminar actividad y su historial; conservar catálogos"]
    J --> K{"¿Eliminación exitosa?"}
    K -->|No| L["Informar fallo y mantener información intacta"]
    L --> Z
    K -->|Sí| M["Actualizar consultas y regresar"]
    M --> Y(["Final: actividad eliminada"])
```

El texto no se guarda en la base de datos, no se considera autenticación y no exige un servicio externo. El código de ejemplo de UI-24 no constituye una elección definitiva de longitud o alfabeto. No se eliminan etiquetas ni ubicaciones por eliminar una actividad; su administración se realiza por separado.

## 10. DF-08 — Administrar etiquetas y ubicaciones

**Objetivo:** reutilizar el flujo de ambos catálogos, manteniendo integridad referencial entre actividades y elementos existentes.

**Entrada:** catálogo elegido. **Salida:** elemento creado, actualizado, desactivado, reactivado, eliminado o sin cambios.

```mermaid
flowchart TD
    A(["Abrir catálogo de etiquetas o ubicaciones"]) --> B{"¿Operación?"}
    B -->|Crear| C["Capturar nombre, descripción opcional y color si es etiqueta"]
    B -->|Modificar| D["Cargar elemento existente; conservar ID"]
    C --> E{"¿Nombre obligatorio y único?"}
    D --> E
    E -->|No| F["Mostrar error y conservar formulario"]
    F --> G{"¿Corregir o cancelar?"}
    G -->|Corregir| V["Editar datos en el formulario"]
    V --> E
    G -->|Cancelar| Z(["Final: sin cambios"])
    E -->|Sí| H["Guardar nuevo elemento o modificar el existente"]
    H --> I["Reflejar modificaciones en todas las actividades vinculadas"]
    I --> Y(["Final: catálogo actualizado"])
    B -->|Desactivar o reactivar| J["Cambiar disponibilidad para nuevas asignaciones; conservar vínculos"]
    J --> Y
    B -->|Eliminar| K{"¿Existen actividades asociadas, incluidas archivadas?"}
    K -->|Sí| L["Impedir eliminación; ofrecer desactivar"]
    L --> M{"¿Desactivar?"}
    M -->|Sí| J
    M -->|No| Z
    K -->|No| N{"¿Confirmar acción de eliminar?"}
    N -->|No| Z
    N -->|Sí| O["Eliminar el elemento sin alterar actividades"]
    O --> Y
    B -->|Cancelar| Z
```

- El nombre se compara con los demás nombres de su catálogo, ignorando mayúsculas y espacios innecesarios (en edición se excluye el ID del propio elemento). Los inactivos también forman parte del catálogo.
- No se requiere texto aleatorio al editar catálogos; los cambios son retroactivos por referencia. No se generan reportes individuales en las actividades asociadas.
- La rama de eliminación no permite borrar un elemento referenciado. La confirmación simple de un elemento sin referencias se propone como convención de interfaz, sin introducir la confirmación reforzada de actividades.
- Las operaciones no se consideran exitosas si no se pudieron guardar. Los mecanismos de consistencia y mensajes técnicos se concretarán en arquitectura.

## 11. DF-09 — Buscar, filtrar, ordenar y paginar

**Objetivo:** explicar el flujo común de recuperación desde Buscar, Filtros o consultas operativas de Agenda y Archivadas.

**Entrada:** criterios de consulta o acceso operativo. **Salida:** resultados consultables o estado sin coincidencias.

```mermaid
flowchart TD
    A(["Abrir consulta"]) --> B{"¿Acceso operativo predeterminado?"}
    B -->|Sí| C["Definir restricciones exactas del acceso: día, retrasadas o archivadas"]
    B -->|No| D["Capturar criterios opcionales en Buscar o Filtros"]
    D --> E{"¿Al menos un criterio indicado?"}
    E -->|No| F["Solicitar algún criterio; no ejecutar búsqueda global vacía"]
    F --> D
    E -->|Sí| G["Aplicar mes, año, día de semana y alcance de archivo cuando correspondan"]
    C --> G
    G --> H{"¿Existen criterios de similitud?"}
    H -->|Sí| I[["DF-10: calcular similitud de cada candidato"]]
    I --> J["Excluir únicamente puntuación global cero"]
    J --> K["Ordenar por similitud descendente; desempatar por fecha de inicio e ID descendentes"]
    H -->|No| L["Ordenar por fecha de inicio reciente e ID; no calcular similitud"]
    K --> M{"¿Hay resultados?"}
    L --> M
    M -->|No| N["Mostrar mensaje sin coincidencias y permitir modificar criterios"]
    N --> X{"¿Cambiar criterios?"}
    X -->|Sí| D
    X -->|No| Z(["Final: salir de consulta"])
    M -->|Sí| O["Mostrar primeros 20 sin revelar el índice"]
    O --> P{"¿Qué hace el usuario?"}
    P -->|Abrir registro| Q["Mostrar detalle; conservar criterios y posición"]
    Q --> P
    P -->|Mostrar más| R{"¿Quedan registros?"}
    R -->|Sí| S["Añadir siguientes 20 en el mismo orden"]
    S --> P
    R -->|No| T["Indicar fin; ocultar Mostrar más"]
    T --> P
    P -->|Modificar criterios| D
    P -->|Salir| Z
```

Mes, año y día de semana son opcionales, pero exactos cuando se indican. Las restricciones estrictas se aplican conjuntamente antes de comparar similitud. Se admiten consultas globales con al menos un criterio; no se obligan fechas ni horas. No se ofrecen operadores lógicos, rangos de fecha/hora ni selección múltiple de una característica categórica.

En las consultas operativas la selección calendario o el atajo retrasadas se resuelve de forma estricta; si se agregan criterios ponderados, se calculan similitudes dentro del alcance. Si solo se seleccionan restricciones, no hay división entre cero porque no se calcula similitud. Los primeros 20 son solo un límite de presentación de cada lote, no un máximo de resultados recuperables. Una actividad de varios días se devuelve como un único registro.

## 12. DF-10 — Calcular similitud de una actividad

**Objetivo:** precisar el subproceso usado por DF-09 para ordenar candidatos, sin mostrar el índice ni guardar resultados en la base de datos.

**Entrada:** actividad candidata, conjunto de criterios ponderados escritos por el usuario y pesos de AG-FUN-01 § 8.2. **Salida:** puntuación S entre 0 y 100; el conjunto C no está vacío.

```mermaid
flowchart TD
    A(["Candidato y criterios ponderados especificados"]) --> B["Formar C; excluir criterios omitidos y restricciones estrictas"]
    B --> C["Asignar pesos; dividir fecha u hora entre inicio y final solo si ambos se especifican"]
    C --> D["Inicializar suma ponderada en cero y calcular suma de pesos de C"]
    D --> E{"¿Quedan criterios de C por evaluar?"}
    E -->|No| F["Calcular S = 100 por suma ponderada dividida entre suma de pesos"]
    F --> Z(["Devolver S, sin almacenar ni mostrar"])
    E -->|Sí| G["Tomar siguiente criterio y dato de la actividad"]
    G --> H{"¿El dato buscado está ausente en la actividad?"}
    H -->|Sí| I["Similitud parcial = 0; mantener su peso"]
    H -->|No| J{"¿Tipo de criterio?"}
    J -->|Fecha u hora| K["Similitud temporal de dos colas normal; sigma 7 días o 3 horas"]
    J -->|Etiqueta, prioridad o estatus| L["Coincidencia binaria: 1 si coincide, 0 si difiere"]
    J -->|Texto| M["Normalizar y comparar palabras o fragmentos; Levenshtein"]
    I --> N["Agregar peso por similitud parcial a suma ponderada"]
    K --> N
    L --> N
    M --> N
    N --> E
```

La fecha tiene peso total de 25%, etiqueta 20%, nombre 15%, ubicación 15%, nota 8%, descripción 5%, hora 5%, historial 3%, prioridad 2% y estatus 2%. Si una palabra exacta se encuentra en una descripción extensa, obtiene similitud 1 para esa palabra; nunca se compara la longitud completa de la nota con una palabra aislada.

La función de similitud temporal, la normalización de pesos y los parámetros textuales se consultan en AG-FUN-01 § 8. Los límites de edición por longitud de palabra, prefijos, distancia circular de reloj y alcance temporal estricto de actividades de varios días se mantienen como convenciones propuestas para validación. No se añaden variables persistidas.

## 13. DF-11 — Exportar respaldo completo

**Entrada:** selección de Exportar respaldo en Ajustes. **Salida:** archivo completo en el destino elegido o retorno sin modificar la base local.

```mermaid
flowchart TD
    A(["Exportar respaldo"]) --> B["Explicar contenido completo y advertir sobre privacidad"]
    B --> C["Elegir nombre y destino mediante selector del dispositivo"]
    C --> D{"¿Confirma la exportación?"}
    D -->|No| Z(["Regresar a Ajustes sin cambios"])
    D -->|Sí| E["Generar copia consistente de las tres tablas y sus relaciones"]
    E --> F{"¿Se guardó y verificó el archivo completo?"}
    F -->|Sí| G["Informar éxito y destino"]
    F -->|No| H["Informar error; no presentar una copia incompleta como válida"]
    G --> Z
    H --> B
```

La exportación no modifica la base local, notas, historial ni catálogos. No requiere Internet ni cuenta. El archivo incluye información privada; la elección de destino es explícita.

## 14. DF-12 — Restaurar respaldo por sustitución

**Entrada:** selección de Restaurar respaldo en Ajustes. **Salida:** sustitución completa confirmada o estado local anterior intacto.

```mermaid
flowchart TD
    A(["Restaurar respaldo"]) --> B["Elegir archivo mediante selector del dispositivo"]
    B --> C{"¿Se seleccionó un archivo?"}
    C -->|No| Z(["Regresar a Ajustes sin cambios"])
    C -->|Sí| D["Validar legibilidad, versión, completitud, coherencia y referencias"]
    D --> E{"¿Respaldo válido y compatible?"}
    E -->|No| F["Informar motivo del rechazo"]
    F --> B
    E -->|Sí| G["Mostrar resumen de la copia"]
    G --> H{"¿Existen actividades o catálogos locales?"}
    H -->|Sí| I["Advertir sustitución total; solicitar confirmación explícita"]
    H -->|No| J["Solicitar confirmación de la restauración"]
    I --> K{"¿Confirma el usuario?"}
    J --> K
    K -->|No| Z
    K -->|Sí| L["Sustituir base completa sin fusión, preservando recuperación del estado previo"]
    L --> M{"¿Restauración íntegra verificada?"}
    M -->|No| N["Preservar o recuperar el estado anterior e informar fallo"]
    N --> Z
    M -->|Sí| O["Informar éxito y actualizar la información visible"]
    O --> P(["Regresar a Ajustes con datos restaurados"])
```

En la rama con datos existentes, se propone que la confirmación requiera transcribir un texto aleatorio antes de habilitar el botón destructivo; la modalidad exacta queda por validar. No se combinan registros ni se modifican artificialmente los historiales o fechas del respaldo. La integridad y los mecanismos técnicos se detallarán en arquitectura.

## 15. Puntos de validación antes de cerrar el diseño de flujos

| Punto | Decisión o verificación |
|---|---|
| VF-01 | Ratificar las convenciones de catálogos inactivos al duplicar, distancia circular de horarios, intervalos de duración cero, límites textuales y fecha estricta en actividades de varios días, identificadas en AG-FUN-01. |
| VF-02 | Confirmar los estados de pantalla ante errores de persistencia, el retorno al formulario y la preservación del contexto; mecanismos técnicos por definir. |
| VF-03 | Confirmar que el motivo de cambio sea accesible en operaciones directas de estatus y archivo; su captura es opcional. |
| VF-04 | Confirmar la confirmación simple de eliminación de elementos de catálogo sin asociaciones; no es una nueva confirmación reforzada. |
| VF-05 | Validar la propuesta de texto aleatorio en restauración sobre bases no vacías; política de sustitución y confirmación explícita ya aprobadas. |

Las convenciones propuestas no se consideran reglas aprobadas por este documento. Los diagramas no dependen de tecnologías ni detallan la implementación técnica de los respaldos o la recuperación de fallos; estos aspectos corresponden a requisitos no funcionales, arquitectura y pruebas.

## 16. Control documental

| Versión | Fecha | Descripción |
|---|---|---|
| 0.1 | 19/12/2026 | Diez diagramas de navegación, operaciones y recuperación; trazabilidad con requisitos aprobados y paneles vigentes. |
| 0.2 | 20/12/2026 | Se incorporan la exportación y restauración de respaldos (DF-11 y DF-12) y los accesos desde Ajustes. |
