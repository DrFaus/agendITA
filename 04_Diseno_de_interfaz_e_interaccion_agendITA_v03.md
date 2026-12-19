# Diseño de interfaz e interacción de agendITA

**Identificador:** AG-UI-01 · **Versión:** 0.3 · **Fecha:** 19/12/2026

**Estado:** Propuesta visual para revisión. No autoriza iniciar programación.

## 1. Alcance

Propuesta móvil basada en AG-DAT-01 y AG-FUN-01 v0.2. Conserva el propósito, el modelo de datos y la identidad visual del boceto original. Las propuestas de interacción y reglas sin aprobar se marcan en cada panel. Acuerdo de esta revisión: unificar Agenda y Calendario, con Semana como vista inicial, Mes como variante, consulta directa mediante filtros y acceso rápido a retrasadas. No se añaden cuentas, sincronización ni notificaciones.

## 2. Inventario y trazabilidad

| ID | Panel | Tipo | Requisitos |
|---|---|---|---|
| UI-01 | Agenda · vista semanal | Pantalla principal unificada | RF-01, RF-02, RF-04, RF-16 |
| UI-02 | Agenda · vista mensual | Variante de UI-01 | RF-01, RF-02, RF-16 |
| UI-04 | Nueva actividad | Formulario reutilizable / modo crear | RF-01, RF-07, RF-08 |
| UI-05 | Detalles opcionales | Variante del formulario UI-04 | RF-01, RF-08, RF-11 |
| UI-06 | Detalle de actividad | Pantalla independiente reutilizada | RF-02, RF-03, RF-04, RF-05, RF-06, RF-17 |
| UI-07 | Editar o reprogramar | Reutilización de UI-04 y UI-05 | RF-03, RF-09, RF-10, RF-11 |
| UI-08 | Duplicar actividad | Variante del formulario de registro | RF-05 · RN-02 |
| UI-09 | Búsqueda especializada | Pantalla independiente | RF-12, RF-13, RF-14 |
| UI-10 | Criterios adicionales | Variante de UI-09 | RF-12, RF-14, RF-15, RF-16 |
| UI-11 | Resultados de consulta | Lista reutilizable / búsqueda / filtros | RF-02, RF-12, RF-13, RF-14, RF-15, RF-16 |
| UI-12 | Ajustes | Pantalla independiente | RF-06, RF-07, RF-08 |
| UI-13 | Catálogo de etiquetas | Pantalla independiente | RF-07 |
| UI-14 | Formulario de etiqueta | Formulario reutilizable / alta y edición | RF-07 |
| UI-15 | Catálogo de ubicaciones | Pantalla independiente | RF-08 |
| UI-16 | Formulario de ubicación | Formulario reutilizable / alta y edición | RF-08 |
| UI-17 | Actividades archivadas | Pantalla independiente | RF-06, RF-12, RF-17 |
| UI-18 | Historial textual | Panel de consulta reutilizable | RF-09, RF-10, RF-15 |
| UI-19 | Filtros de consulta | Panel reutilizable | RF-02, RF-06, RF-16 |
| UI-20 | Cambio de estatus | Selector emergente reutilizable | RF-04, RF-09 |
| UI-21 | Motivo de modificación | Ventana emergente reutilizable | RF-03, RF-09, RF-10 |
| UI-22 | Archivar o restaurar | Ventana emergente reutilizable | RF-06 |
| UI-23 | Descartar cambios | Ventana emergente reutilizable | RF-01, RF-03, RF-05, RF-07, RF-08 |
| UI-24 | Eliminación reforzada | Ventana emergente reutilizable | RF-17 · DAT-12 |

## 3. Especificación de pantallas

Cada sección reúne su maqueta y especificación. El identificador UI-03 se retira: su franja semanal forma parte de UI-01. Los demás identificadores se conservan para mantener las referencias. Los ejemplos son ficticios.

### UI-01 — Agenda · vista semanal

![UI-01 — Agenda · vista semanal](paneles/UI-01.png)

**Tipo:** Pantalla principal unificada  
**Trazabilidad:** RF-01, RF-02, RF-04, RF-16


- **Inicio de la aplicación:** Agenda abre en vista semanal con el día actual seleccionado. La franja de siete días permite consultar cada jornada; anterior, siguiente y Hoy permiten navegar.
- **Actividades del día:** Bajo la franja se muestran las tarjetas de la fecha seleccionada, incluyendo las actividades sin horario. Tocar una tarjeta abre UI-06.
- **Retrasadas siempre accesibles:** El acceso rápido abre una lista filtrada de retrasadas no archivadas, sin restringirla a la fecha o al periodo visible.
- **Consulta por filtros:** UI-19 permite pedir una lista de actividades por criterios específicos, sin duplicar la sección Calendario. La barra inferior contiene Agenda, Buscar y Ajustes.

**Por validar:** Tratamiento visual de muchas actividades, orden de tarjetas dentro del día y cálculo de retraso sin hora final.

### UI-02 — Agenda · vista mensual

![UI-02 — Agenda · vista mensual](paneles/UI-02.png)

**Tipo:** Variante de UI-01  
**Trazabilidad:** RF-01, RF-02, RF-16


- **Mismo módulo:** Cambiar entre Semana y Mes sin abandonar Agenda. El mes ofrece una visión global y selecciona un día para consultar sus actividades.
- **Indicadores de fecha:** Los colores se corresponden con etiquetas, no con prioridad. La lista del día incluye los nombres y etiquetas de forma textual.
- **Navegación temporal:** Anterior, siguiente y Hoy actualizan el periodo. Nueva actividad toma como valor inicial la fecha seleccionada.
- **Controles compartidos:** Filtros y retrasadas abren las mismas consultas que en la vista semanal. La programación y los detalles provienen del mismo registro.

**Por validar:** Representación de actividades de varios días y de días con muchas etiquetas.

### UI-04 — Nueva actividad

![UI-04 — Nueva actividad](paneles/UI-04.png)

**Tipo:** Formulario reutilizable · modo crear  
**Trazabilidad:** RF-01, RF-07, RF-08


- **Captura mínima:** El nombre es el único campo de ingreso manual indispensable si se aceptan los valores iniciales. Fecha actual o seleccionada; final igual a inicio; prioridad normal.
- **Datos opcionales:** Las horas son independientes. Etiqueta se elige de un catálogo de registros activos. No se obliga a proporcionar ubicación, descripción o notas.
- **Validación:** Nombre no vacío; fecha final no anterior al inicio; si están definidas ambas horas en un mismo día, hora final no anterior a la de inicio.
- **Al guardar:** Se crea un identificador nuevo y se generan fechas de auditoría e historial de creación. Estatus inicial pendiente.

**Por validar:** Selector de fecha/hora y tratamiento de combinaciones horarias incompletas.

### UI-05 — Detalles opcionales

![UI-05 — Detalles opcionales](paneles/UI-05.png)

**Tipo:** Variante del formulario UI-04  
**Trazabilidad:** RF-01, RF-08, RF-11


- **Complejidad progresiva:** El mismo formulario conserva los valores previos; “Más detalles” expande los datos menos frecuentes. La programación queda resumida y editable.
- **Separación conceptual:** Descripción: contexto o propósito. Nota de actividad: observaciones del usuario. Ninguna es requisito para guardar.
- **Ubicación mixta:** Escribir un lugar libre o elegir un lugar del catálogo. El sistema conserva una única fuente de la ubicación; ambas pueden quedar vacías.
- **Interacción:** Colapsar la sección no borra sus valores; cancelar el formulario con cambios solicita confirmación.

**Por validar:** Presentación del selector mixto y política para altas rápidas de catálogos desde el formulario.

### UI-06 — Detalle de actividad

![UI-06 — Detalle de actividad](paneles/UI-06.png)

**Tipo:** Pantalla independiente reutilizada  
**Trazabilidad:** RF-02, RF-03, RF-04, RF-05, RF-06, RF-17


- **Consulta integral:** Muestra el registro vigente, incluidas ubicación, descripción y nota. Puede abrirse desde cualquier listado, calendario o resultado.
- **Actualizar estatus:** Selector de pendiente, suspendida, completada o cancelada. La elección modifica el mismo registro y deja historial.
- **Operaciones habituales:** Editar, reprogramar, duplicar y archivar. La nota se puede modificar mediante el formulario reutilizado, directamente en su sección.
- **Eliminar:** Acción destructiva claramente separada y protegida por confirmación reforzada.

**Por validar:** Flujo exacto de cambios de estatus, edición de notas y disponibilidad de acciones sobre archivadas.

### UI-07 — Editar o reprogramar

![UI-07 — Editar o reprogramar](paneles/UI-07.png)

**Tipo:** Reutilización de UI-04 y UI-05  
**Trazabilidad:** RF-03, RF-09, RF-10, RF-11


- **Mismo formulario:** Precarga todos los datos vigentes de la actividad. Editar no es crear otra actividad y no cambia su identificador.
- **Programación:** Las fechas y horas se pueden modificar sin perder información de la cita previa: los valores modificados quedan documentados como texto.
- **Motivo opcional:** Al guardar una modificación se ofrece una nota de cambio. El historial añade un reporte de esa operación.
- **Validación:** Aplicar las mismas reglas de captura. Salir sin guardar no debe alterar el registro vigente.

**Por validar:** Confirmar qué modificaciones se registran y en qué momento se solicita el motivo.

### UI-08 — Duplicar actividad

![UI-08 — Duplicar actividad](paneles/UI-08.png)

**Tipo:** Variante del formulario de registro  
**Trazabilidad:** RF-05 · RN-02


- **Nueva fecha requerida:** No permitir crear la copia hasta que el usuario seleccione una fecha de inicio explícita. Puede revisar los demás campos antes de confirmar.
- **Datos propuestos:** Copiar los datos descriptivos y los horarios; ajustar fecha final conservando la extensión temporal de la original.
- **Independencia:** Crear identidad y marcas de tiempo nuevas. Propuesta: estatus pendiente, no archivada, nota de actividad vacía e historial inicial propio.
- **Protección de la original:** Ni la apertura del formulario ni la creación de la copia alteran el registro original.

**Por validar:** Las reglas de copia y ajuste temporal son RN-02, aún pendientes de aprobación.

### UI-09 — Búsqueda especializada

![UI-09 — Búsqueda especializada](paneles/UI-09.png)

**Tipo:** Pantalla independiente  
**Trazabilidad:** RF-12, RF-13, RF-14


- **Criterios independientes:** El usuario puede introducir solamente una fecha, una etiqueta, un nombre, una ubicación o un fragmento de nota. Los campos no son obligatorios individualmente.
- **Sin búsqueda semántica:** Comparación textual tolerante a errores tipográficos; el catálogo se compara por identificador.
- **Más criterios:** Abre el mismo formulario con opciones temporales y textuales adicionales. No obliga al usuario a ver todos los campos en cada consulta.
- **Resultados:** Buscar con criterios definidos abre la lista ordenada por similitud. El índice queda oculto.

**Por validar:** Qué sucede si se busca sin criterios: sugerencia de permitir consultar todo solo mediante filtros o volver a agenda.

### UI-10 — Criterios adicionales

![UI-10 — Criterios adicionales](paneles/UI-10.png)

**Tipo:** Variante de UI-09  
**Trazabilidad:** RF-12, RF-14, RF-15, RF-16


- **Recuerdos temporales parciales:** Fecha final, día de semana, mes, año y horas por separado. Se pueden indicar aunque no se conozca el resto de la programación.
- **Texto adicional:** Búsqueda por descripción e historial acumulado, incluidas notas de cambio. El historial no reconstruye versiones pasadas.
- **Filtros estrictos propuestos:** Estatus, prioridad y alcance de archivo se configurarían en panel común; no son puntuaciones de similitud.
- **Preservar la consulta:** Al volver al formulario principal se mantienen los criterios agregados; los resultados se recalculan al buscar.

**Por validar:** Peso y tratamiento de criterios derivados, fechas inicial/final, umbral, empates, y eventual búsqueda por metadatos automáticos.

### UI-11 — Resultados de consulta

![UI-11 — Resultados de consulta](paneles/UI-11.png)

**Tipo:** Lista reutilizable · búsqueda / filtros  
**Trazabilidad:** RF-02, RF-12, RF-13, RF-14, RF-15, RF-16


- **Orden interno:** Coincidencias ordenadas de mayor a menor similitud. La fecha tiene la máxima ponderación cuando se especifica, seguida por etiqueta.
- **Información visible:** Nombre, programación, etiqueta, estatus y un fragmento pertinente. No se muestran porcentajes ni índices internos.
- **Reutilización:** Desde Agenda, la misma lista muestra los resultados exactos de UI-19, con título Actividades filtradas y sin referencia a similitud. Tocar una tarjeta abre UI-06; volver conserva la consulta.
- **Estado sin resultados:** Mostrar que no hay coincidencias y permitir editar o limpiar los criterios. El modo filtrado conserva fecha, filtros y navegación de Agenda.

**Por validar:** Umbral y desempates de similitud, orden inicial de resultados filtrados y fragmento pertinente.

### UI-12 — Ajustes

![UI-12 — Ajustes](paneles/UI-12.png)

**Tipo:** Pantalla independiente  
**Trazabilidad:** RF-06, RF-07, RF-08


- **Administración:** Acceso a catálogos de etiquetas y ubicaciones. No se requiere configurar catálogos para registrar una actividad.
- **Archivo:** Ruta estable para acceder a las actividades archivadas, independiente de la navegación principal.
- **Alcance reducido:** No se agregan cuentas, notificaciones, sincronización ni estadísticas. No se crean ajustes que carecen de una función aprobada.

**Por validar:** Si después se validan preferencias de visualización, se añadirán aquí, no como obligación inicial.

### UI-13 — Catálogo de etiquetas

![UI-13 — Catálogo de etiquetas](paneles/UI-13.png)

**Tipo:** Pantalla independiente  
**Trazabilidad:** RF-07


- **Gestión:** Buscar por nombre y consultar activas, inactivas o todas. Tocar una etiqueta abre su formulario de edición.
- **Identidad estable:** Renombrar una etiqueta no obliga a editar todas las actividades vinculadas. El color se utiliza en las vistas de calendario.
- **Desactivación:** Las etiquetas inactivas no se ofrecen en nuevos registros, pero se conservan para consulta histórica.
- **No eliminación accidental:** Se propone omitir la eliminación física desde esta interfaz. El catálogo ofrece desactivar y reactivar.

**Por validar:** Manejo de nombres duplicados y de una etiqueta inactiva al editar una actividad previa.

### UI-14 — Formulario de etiqueta

![UI-14 — Formulario de etiqueta](paneles/UI-14.png)

**Tipo:** Formulario reutilizable · alta y edición  
**Trazabilidad:** RF-07


- **Datos:** Nombre obligatorio, color con valor inicial, descripción opcional y disponibilidad activa por defecto. El alta comparte los mismos controles con valores vacíos o iniciales.
- **Identificador:** El sistema asigna el identificador; el usuario no lo captura ni modifica. Editar conserva las referencias históricas.
- **Disponibilidad:** Desmarcar «Etiqueta activa» la inhabilita para nuevas asignaciones; marcar permite reutilizarla.
- **Validación:** Propuesta: evitar nombres duplicados ignorando mayúsculas y espacios innecesarios.

**Por validar:** Paleta de colores definitiva, confirmación al desactivar y política de nombres duplicados.

### UI-15 — Catálogo de ubicaciones

![UI-15 — Catálogo de ubicaciones](paneles/UI-15.png)

**Tipo:** Pantalla independiente  
**Trazabilidad:** RF-08


- **Lugares frecuentes:** Buscar y listar ubicaciones activas, inactivas o todas. Tocar un lugar abre su formulario de edición.
- **Uso optativo:** No exige registrar en catálogo cada lugar. Se mantiene escritura libre en la actividad.
- **Preservar registros:** La desactivación conserva vínculos anteriores, pero evita que el lugar se seleccione para nuevas asignaciones.

**Por validar:** Validar duplicados, nombres de ubicaciones y si se ofrecerá guardar un lugar libre como nuevo elemento del catálogo.

### UI-16 — Formulario de ubicación

![UI-16 — Formulario de ubicación](paneles/UI-16.png)

**Tipo:** Formulario reutilizable · alta y edición  
**Trazabilidad:** RF-08


- **Datos:** Nombre obligatorio, descripción opcional y estado activa por defecto. El identificador es automático.
- **Edición:** Cambiar el nombre no crea un lugar nuevo ni rompe sus asociaciones. Desactivar conserva registros históricos.
- **Validación:** Propuesta: impedir nombres duplicados equivalentes en el catálogo.
- **Alcance:** No se requiere geolocalización, dirección estructurada ni mapas externos.

**Por validar:** Confirmar política de duplicados y qué sucede con una ubicación inactiva en actividades previamente vinculadas.

### UI-17 — Actividades archivadas

![UI-17 — Actividades archivadas](paneles/UI-17.png)

**Tipo:** Pantalla independiente  
**Trazabilidad:** RF-06, RF-12, RF-17


- **Consulta separada:** Las archivadas se omiten de las vistas de Agenda por defecto; se proponen accesibles desde ajustes y el filtro de búsqueda.
- **Búsqueda:** Localizar por nombre y refinamiento mediante filtros reutilizables. El historial y los demás datos permanecen íntegros.
- **Restauración:** Al abrir una tarjeta se usa UI-06, sustituyendo Archivar por Restaurar. Propuesta: conservar el estatus previo y retirar solo la condición de archivo.
- **Eliminación:** Si se habilita eliminar desde el detalle, se aplica la misma confirmación reforzada, sin atajos.

**Por validar:** Reglas de archivado/restauración, alcance en búsquedas y si se permite editar directamente una archivada.

### UI-18 — Historial textual

![UI-18 — Historial textual](paneles/UI-18.png)

**Tipo:** Panel de consulta reutilizable  
**Trazabilidad:** RF-09, RF-10, RF-15


- **Reporte acumulativo:** Se muestra el texto generado por el sistema, con fecha y hora, cambios de valores y motivo opcional. El usuario no edita manualmente el reporte.
- **No hay versiones separadas:** No se reconstruyen versiones anteriores ni se ofrecen acciones de revertir; la única información anterior es la consignada en el texto.
- **Consulta:** Se propone mostrar el contenido completo con desplazamiento, conservando legibilidad incluso al crecer.
- **Búsqueda:** El motor de búsqueda puede consultar fragmentos de este reporte.

**Por validar:** Formato final del reporte, orden de lectura y qué cambios deben incluirse.

### UI-19 — Filtros de consulta

![UI-19 — Filtros de consulta](paneles/UI-19.png)

**Tipo:** Panel reutilizable  
**Trazabilidad:** RF-02, RF-06, RF-16


- **Consulta directa:** En Agenda, el usuario selecciona condiciones concretas y consulta una lista exacta de actividades sin salir del módulo. Se reutiliza UI-11 en modo filtrado, no por similitud.
- **Alcance temporal:** Propuesta: fecha seleccionada, semana visible, mes visible o todas las fechas; permitir especificar fechas si se valida esa opción. El atajo de retrasadas usa todas las fechas.
- **Condiciones:** Estatus, prioridad, etiqueta y archivo. Los criterios se aplican como restricciones; solo retrasadas es una condición derivada, no un estatus.
- **Reutilización contextual:** En Buscar solo se aplican filtros estrictos a sus resultados sin sustituir los criterios de similitud. En Archivo se conserva el alcance archivado.

**Por validar:** Selección múltiple, combinación AND/OR, periodos personalizados y orden predeterminado del listado filtrado.

### UI-20 — Cambio de estatus

![UI-20 — Cambio de estatus](paneles/UI-20.png)

**Tipo:** Selector emergente reutilizable  
**Trazabilidad:** RF-04, RF-09


- **Cuatro valores:** Pendiente, suspendida, completada y cancelada. No existe en progreso; retrasada se calcula y no se selecciona.
- **Confirmación:** Propuesta: aplicar el nuevo valor de forma explícita, conservar el registro y generar reporte si cambia el estatus.
- **No equivale a eliminar:** Cancelar una actividad significa no realizarla, conservando datos, notas e historial.
- **Cancelar la ventana:** Cierra el selector sin modificar el valor.

**Por validar:** Transiciones de estatus y si se solicita la nota de cambio en cada transición.

### UI-21 — Motivo de modificación

![UI-21 — Motivo de modificación](paneles/UI-21.png)

**Tipo:** Ventana emergente reutilizable  
**Trazabilidad:** RF-03, RF-09, RF-10


- **Nota opcional:** Permite explicar la razón de una modificación sin hacer obligatorio documentar cada cambio. El botón permite guardar sin escribir motivo.
- **Agrupación:** Propuesta: el reporte de una operación incluye todos los campos modificados y una nota de motivo común.
- **Confirmación de guardado:** Guardar sustituye valores vigentes y añade el reporte; volver a edición mantiene el formulario sin realizar cambios todavía.

**Por validar:** En qué operaciones mostrar esta ventana y si se desea permitir omitirla mediante una preferencia futura.

### UI-22 — Archivar o restaurar

![UI-22 — Archivar o restaurar](paneles/UI-22.png)

**Tipo:** Ventana emergente reutilizable  
**Trazabilidad:** RF-06


- **Archivar:** Retira la actividad de las vistas habituales, sin eliminarla ni alterar sus datos. Propuesta: conservar estatus y activar la marca archivada.
- **Restaurar:** La variante cambia título y acción a “Restaurar actividad”: informa que volverá a las vistas habituales, conservando sus datos.
- **Cancelar:** No altera el registro. No exige el texto de confirmación reforzada, porque es una operación reversible.

**Por validar:** Cuándo conviene solicitar confirmación y cómo tratar el reporte de archivado o restauración.

### UI-23 — Descartar cambios

![UI-23 — Descartar cambios](paneles/UI-23.png)

**Tipo:** Ventana emergente reutilizable  
**Trazabilidad:** RF-01, RF-03, RF-05, RF-07, RF-08


- **Protección del formulario:** Se propone activar solo cuando el usuario intenta abandonar un formulario con cambios no guardados. No surge en consultas de solo lectura.
- **Seguir editando:** Acción principal; conserva todos los campos de la sesión de edición.
- **Descartar:** Pierde los cambios aún no guardados. El registro que ya existía permanece sin modificaciones y no se genera historial.

**Por validar:** Comportamiento ante retroceso del sistema, cierre de la app y posibles borradores locales.

### UI-24 — Eliminación reforzada

![UI-24 — Eliminación reforzada](paneles/UI-24.png)

**Tipo:** Ventana emergente reutilizable  
**Trazabilidad:** RF-17 · DAT-12


- **Advertencia explícita:** Identifica la acción irreversible y comunica que la actividad y el historial se eliminan de forma permanente.
- **Candado acordado:** Genera un texto aleatorio transitorio. La persona debe transcribirlo correctamente antes de poder activar Eliminar actividad.
- **Estado del ejemplo:** Texto incompleto: botón deshabilitado. Si el texto coincide, se habilita el botón destructivo y únicamente su activación confirma la eliminación.
- **Cancelar:** Cerrar o equivocarse no modifica los datos. No es autenticación ni requiere un servicio de CAPTCHA externo.

**Por validar:** Longitud y alfabeto del texto, consideración de mayúsculas y tratamiento de nuevos intentos.

## 4. Navegación propuesta

- Agenda (UI-01 / UI-02) → seleccionar día → detalle (UI-06) o nueva actividad (UI-04).
- Agenda → Filtros (UI-19) → lista exacta de actividades (UI-11, modo filtrado) → detalle; el acceso rápido a retrasadas abre esa misma lista sin limitar fechas.
- Buscar (UI-09 / UI-10) → resultados (UI-11) → detalle.
- Ajustes (UI-12) → etiquetas (UI-13 / UI-14), ubicaciones (UI-15 / UI-16) o archivadas (UI-17).
- Detalle (UI-06) → editar (UI-07), duplicar (UI-08), historial (UI-18), estatus (UI-20), motivo (UI-21), archivar/restaurar (UI-22), eliminación (UI-24).
- Filtros (UI-19) se reutilizan según contexto; descartar cambios (UI-23) se reutiliza en formularios con modificaciones pendientes.

## 5. Validación pendiente

Ratificar los detalles de los filtros y estados vacíos, reglas pendientes de AG-FUN-01 y AG-DAT-01. Las variantes (edición, alta, duplicación, restauración, etc.) reutilizan componentes, pero cada modo tiene reglas y efectos propios. Validar tamaños y comportamiento con teclado, desplazamiento y accesibilidad antes de seleccionar tecnología e implementar.

## 6. Control documental

| Versión | Fecha | Descripción |
|---|---|---|
| 0.2 | 19/12/2026 | Catálogo de 24 bocetos, trazabilidad funcional y supuestos por validar. |
| 0.3 | 19/12/2026 | Unificación de Agenda y Calendario; tres destinos de navegación, 23 bocetos y lista filtrada reutilizable. UI-03 queda absorbida por UI-01. |
