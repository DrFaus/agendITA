# Diseño de interfaz e interacción de agendITA

**Identificador:** AG-UI-01 · **Versión:** 0.5 · **Fecha:** 20/12/2026

**Estado:** Diseño consolidado conforme a los acuerdos funcionales; convenciones visuales y operativas por validar. No autoriza iniciar programación.

## 1. Alcance

Propuesta móvil basada en AG-DAT-01 v0.3, AG-FUN-01 v0.5 y AG-RNF-01 v0.2. Conserva el propósito, el modelo de datos y la identidad visual del boceto original. AG-FUN-01 es la fuente de verdad de las reglas de negocio; este documento describe la interacción y los ejemplos visuales. Los detalles por validar se identifican en cada panel. Agenda unificada: Semana inicial, Mes como variante, filtros y búsqueda con un único motor y acceso rápido estricto a retrasadas. Esta revisión incorpora la advertencia de conflicto horario (UI-25), la paginación en lotes de 20 y las reglas de catálogos. En v0.5 se incorporan exportación y restauración manual en Ajustes (UI-26 y UI-27), sin cuentas, sincronización ni notificaciones.

## 2. Inventario y trazabilidad

| ID | Panel | Tipo | Requisitos |
|---|---|---|---|
| UI-01 | Agenda · vista semanal | Pantalla principal unificada | RF-01, RF-02, RF-04, RF-16 |
| UI-02 | Agenda · vista mensual | Variante de UI-01 | RF-01, RF-02, RF-16 |
| UI-04 | Nueva actividad | Formulario reutilizable / modo crear | RF-01, RF-07, RF-08, RF-18 |
| UI-05 | Detalles opcionales | Variante del formulario UI-04 | RF-01, RF-08, RF-11 |
| UI-06 | Detalle de actividad | Pantalla independiente reutilizada | RF-02, RF-03, RF-04, RF-05, RF-06, RF-17 |
| UI-07 | Editar o reprogramar | Reutilización de UI-04 y UI-05 | RF-03, RF-09, RF-10, RF-11, RF-18 |
| UI-08 | Duplicar actividad | Variante del formulario de registro | RF-05, RF-18 · RN-02 |
| UI-09 | Búsqueda especializada | Pantalla independiente | RF-12, RF-13, RF-14 |
| UI-10 | Criterios adicionales | Variante de UI-09 | RF-12, RF-14, RF-15, RF-16 |
| UI-11 | Resultados de consulta | Lista reutilizable / búsqueda / filtros | RF-02, RF-12, RF-13, RF-14, RF-15, RF-16 |
| UI-12 | Ajustes | Pantalla independiente | RF-06, RF-07, RF-08, RF-19, RF-20 |
| UI-13 | Catálogo de etiquetas | Pantalla independiente | RF-07 |
| UI-14 | Formulario de etiqueta | Formulario reutilizable / alta y edición | RF-07 |
| UI-15 | Catálogo de ubicaciones | Pantalla independiente | RF-08 |
| UI-16 | Formulario de ubicación | Formulario reutilizable / alta y edición | RF-08 |
| UI-17 | Actividades archivadas | Pantalla independiente | RF-06, RF-12, RF-17 |
| UI-18 | Historial textual | Panel de consulta reutilizable | RF-09, RF-10, RF-15 |
| UI-19 | Filtros de consulta | Panel reutilizable | RF-02, RF-06, RF-12, RF-13, RF-16 |
| UI-20 | Cambio de estatus | Selector emergente reutilizable | RF-04, RF-09 |
| UI-21 | Motivo de modificación | Ventana emergente reutilizable | RF-03, RF-09, RF-10 |
| UI-22 | Archivar o restaurar | Ventana emergente reutilizable | RF-06 |
| UI-23 | Descartar cambios | Ventana emergente reutilizable | RF-01, RF-03, RF-05, RF-07, RF-08 |
| UI-24 | Eliminación reforzada | Ventana emergente reutilizable | RF-17 · DAT-12 |
| UI-25 | Advertencia de conflicto | Ventana emergente reutilizable | RF-18 · RN-06 |
| UI-26 | Exportar respaldo | Pantalla independiente | RF-19 · RNF-05 |
| UI-27 | Restaurar respaldo | Pantalla independiente | RF-20 · RNF-06 · RNF-07 |

## 3. Especificación de pantallas

Cada sección reúne su maqueta y especificación. El identificador UI-03 se retira: su franja semanal forma parte de UI-01. Los demás identificadores se conservan para mantener las referencias. Los ejemplos son ficticios.

### UI-01 — Agenda · vista semanal

![UI-01 — Agenda · vista semanal](peneles/UI-01.png)

**Tipo:** Pantalla principal unificada  
**Trazabilidad:** RF-01, RF-02, RF-04, RF-16


- **Inicio de la aplicación:** Agenda abre en vista semanal con el día actual seleccionado. La franja de siete días permite consultar cada jornada; anterior, siguiente y Hoy permiten navegar.
- **Actividades del día:** Bajo la franja se muestran las tarjetas de la fecha seleccionada, incluyendo las actividades sin horario. Tocar una tarjeta abre UI-06.
- **Retrasadas siempre accesibles:** El acceso rápido abre una lista filtrada de retrasadas no archivadas, sin restringirla a la fecha o al periodo visible.
- **Consulta por filtros:** UI-19 permite pedir una lista de actividades por criterios específicos, sin duplicar la sección Calendario. La barra inferior contiene Agenda, Buscar y Ajustes.

**Por validar:** Tratamiento visual de muchas actividades y orden de tarjetas dentro del día. RN-01 define el retraso.

### UI-02 — Agenda · vista mensual

![UI-02 — Agenda · vista mensual](peneles/UI-02.png)

**Tipo:** Variante de UI-01  
**Trazabilidad:** RF-01, RF-02, RF-16


- **Mismo módulo:** Cambiar entre Semana y Mes sin abandonar Agenda. El mes ofrece una visión global y selecciona un día para consultar sus actividades.
- **Indicadores de fecha:** Los colores se corresponden con etiquetas, no con prioridad. Las actividades de varios días aparecen en cada fecha abarcada, sin duplicar el registro.
- **Navegación temporal:** Anterior, siguiente y Hoy actualizan el periodo. Nueva actividad toma como valor inicial la fecha seleccionada.
- **Controles compartidos:** Filtros y retrasadas abren las mismas consultas que en la vista semanal. La programación y los detalles provienen del mismo registro.

**Por validar:** Representación visual de días con muchas etiquetas.

### UI-04 — Nueva actividad

![UI-04 — Nueva actividad](peneles/UI-04.png)

**Tipo:** Formulario reutilizable · modo crear  
**Trazabilidad:** RF-01, RF-07, RF-08, RF-18


- **Captura mínima:** El nombre es el único campo de ingreso manual indispensable si se aceptan los valores iniciales. Fecha actual o seleccionada; final igual a inicio; prioridad normal.
- **Datos opcionales:** Las horas son independientes. Etiqueta se elige de un catálogo de registros activos. No se obliga a proporcionar ubicación, descripción o notas.
- **Validación:** Nombre no vacío; fecha final no anterior al inicio; si están definidas ambas horas en un mismo día, hora final no anterior a la de inicio.
- **Al guardar:** Se valida la programación; si hay conflicto, se abre UI-25. Al confirmar se crea el registro y su historial con estatus pendiente.

**Por validar:** Selector visual de fecha y hora.

### UI-05 — Detalles opcionales

![UI-05 — Detalles opcionales](peneles/UI-05.png)

**Tipo:** Variante del formulario UI-04  
**Trazabilidad:** RF-01, RF-08, RF-11


- **Complejidad progresiva:** El mismo formulario conserva los valores previos; “Más detalles” expande los datos menos frecuentes. La programación queda resumida y editable.
- **Separación conceptual:** Descripción: contexto o propósito. Nota de actividad: observaciones del usuario. Ninguna es requisito para guardar.
- **Ubicación mixta:** Escribir un lugar libre o elegir un lugar del catálogo. El sistema conserva una única fuente de la ubicación; ambas pueden quedar vacías.
- **Interacción:** Colapsar la sección no borra sus valores; cancelar el formulario con cambios solicita confirmación.

**Por validar:** Presentación del selector mixto y política para altas rápidas de catálogos desde el formulario.

### UI-06 — Detalle de actividad

![UI-06 — Detalle de actividad](peneles/UI-06.png)

**Tipo:** Pantalla independiente reutilizada  
**Trazabilidad:** RF-02, RF-03, RF-04, RF-05, RF-06, RF-17


- **Consulta integral:** Muestra el registro vigente, incluidas ubicación, descripción y nota. Puede abrirse desde cualquier listado, calendario o resultado.
- **Actualizar estatus:** Selector de pendiente, suspendida, completada o cancelada. La elección modifica el mismo registro y deja historial.
- **Operaciones habituales:** Editar, reprogramar, duplicar y archivar. La nota se puede modificar mediante el formulario reutilizado, directamente en su sección.
- **Eliminar:** Acción destructiva claramente separada y protegida por confirmación reforzada.

**Por validar:** Presentación de edición de notas y detalle de archivadas.

### UI-07 — Editar o reprogramar

![UI-07 — Editar o reprogramar](peneles/UI-07.png)

**Tipo:** Reutilización de UI-04 y UI-05  
**Trazabilidad:** RF-03, RF-09, RF-10, RF-11, RF-18


- **Mismo formulario:** Precarga todos los datos vigentes de la actividad. Editar no es crear otra actividad y no cambia su identificador.
- **Programación:** Las fechas y horas se pueden modificar sin perder información de la cita previa: los valores modificados quedan documentados como texto.
- **Motivo opcional:** Al guardar una modificación se ofrece una nota de cambio. El historial añade un reporte de esa operación.
- **Validación:** Aplicar las mismas reglas de captura; una superposición advertida abre UI-25 antes de guardar. Salir sin guardar no altera el registro.

**Por validar:** Presentación concreta de la nota opcional de motivo.

### UI-08 — Duplicar actividad

![UI-08 — Duplicar actividad](peneles/UI-08.png)

**Tipo:** Variante del formulario de registro  
**Trazabilidad:** RF-05, RF-18 · RN-02


- **Nueva fecha requerida:** No permitir crear la copia hasta que el usuario seleccione una fecha de inicio explícita. Puede revisar los demás campos antes de confirmar.
- **Datos copiados:** Copiar los datos descriptivos y horarios; ajustar fecha final conservando los días de extensión. Se pueden editar antes de guardar.
- **Independencia:** Crear identidad y marcas de tiempo nuevas: pendiente, no archivada, nota de actividad vacía e historial inicial propio.
- **Guardado:** La copia no modifica la original. Si coincide en horario, se abre la advertencia UI-25.

**Por validar:** Verificar cómo presentar referencias a elementos de catálogo inactivos en una copia.

### UI-09 — Búsqueda especializada

![UI-09 — Búsqueda especializada](peneles/UI-09.png)

**Tipo:** Pantalla independiente  
**Trazabilidad:** RF-12, RF-13, RF-14


- **Criterios independientes:** El usuario puede introducir solamente una fecha, una etiqueta, un nombre, una ubicación o un fragmento de nota. Los campos no son obligatorios individualmente.
- **Sin búsqueda semántica:** Comparación textual tolerante a errores tipográficos; el catálogo se compara por identificador.
- **Más criterios:** Abre el mismo formulario con opciones temporales y textuales adicionales. No obliga al usuario a ver todos los campos en cada consulta.
- **Resultados:** Se requiere al menos un criterio, sin obligar mes ni año. UI-11 muestra resultados en lotes de 20, sin índice de similitud.

**Por validar:** Presentación de avisos cuando no se indica ningún criterio.

### UI-10 — Criterios adicionales

![UI-10 — Criterios adicionales](peneles/UI-10.png)

**Tipo:** Variante de UI-09  
**Trazabilidad:** RF-12, RF-14, RF-15, RF-16


- **Recuerdos temporales parciales:** Fecha final, día de semana, mes, año y horas por separado. Se pueden indicar aunque no se conozca el resto de la programación.
- **Texto adicional:** Búsqueda por descripción e historial acumulado, incluidas notas de cambio. El historial no reconstruye versiones pasadas.
- **Criterios compartidos:** Mes, año y día de semana son estrictos cuando se indican. UI-19 comparte estatus y prioridad ponderados y alcance estricto de archivo.
- **Preservar la consulta:** Al volver al formulario principal se mantienen los criterios agregados; los resultados se recalculan al buscar.

**Por validar:** Presentación de criterios derivados y conservación de valores al regresar.

### UI-11 — Resultados de consulta

![UI-11 — Resultados de consulta](peneles/UI-11.png)

**Tipo:** Lista reutilizable · búsqueda / filtros  
**Trazabilidad:** RF-02, RF-12, RF-13, RF-14, RF-15, RF-16


- **Orden y paginación:** Coincidencias por similitud descendente; excluye puntuaciones cero, sin umbral adicional. Se muestran 20 y Mostrar más si hay resultados restantes.
- **Información visible:** Nombre, programación, etiqueta, estatus y un fragmento pertinente. No se muestran porcentajes ni índices internos.
- **Reutilización:** Desde Agenda, se usa la misma lista del motor común, con título Actividades filtradas. Los accesos operativos y los criterios exclusivamente estrictos no calculan similitud.
- **Estado sin resultados:** Mostrar que no hay coincidencias y permitir editar o limpiar los criterios. El modo filtrado conserva fecha, filtros y navegación de Agenda.

**Por validar:** Selección visual del fragmento pertinente y diseño del control Mostrar más al final de cada lote.

### UI-12 — Ajustes

![UI-12 — Ajustes](peneles/UI-12.png)

**Tipo:** Pantalla independiente  
**Trazabilidad:** RF-06, RF-07, RF-08, RF-19, RF-20


- **Administración:** Acceso a catálogos de etiquetas y ubicaciones. No se requiere configurar catálogos para registrar una actividad.
- **Archivo:** Ruta estable para acceder a las actividades archivadas, independiente de la navegación principal.
- **Respaldos:** Acceso a exportar una copia completa (UI-26) o restaurar un archivo válido por sustitución de toda la base local (UI-27).
- **Alcance reducido:** No se agregan cuentas, notificaciones, sincronización ni estadísticas.

**Por validar:** Si después se validan preferencias de visualización, se añadirán aquí, no como obligación inicial.

### UI-13 — Catálogo de etiquetas

![UI-13 — Catálogo de etiquetas](peneles/UI-13.png)

**Tipo:** Pantalla independiente  
**Trazabilidad:** RF-07


- **Gestión:** Buscar por nombre y consultar activas, inactivas o todas. Tocar una etiqueta abre su formulario de edición.
- **Identidad estable:** Renombrar una etiqueta no obliga a editar todas las actividades vinculadas. El color se utiliza en las vistas de calendario.
- **Desactivación:** Las etiquetas inactivas no se ofrecen en nuevos registros, pero se conservan para consulta histórica.
- **Eliminar o desactivar:** Eliminar solo se permite si no hay actividades vinculadas, incluso archivadas. Si las hay, se puede desactivar sin perder asociaciones.

**Por validar:** Presentación de avisos de nombre duplicado y de referencia inactiva.

### UI-14 — Formulario de etiqueta

![UI-14 — Formulario de etiqueta](peneles/UI-14.png)

**Tipo:** Formulario reutilizable · alta y edición  
**Trazabilidad:** RF-07


- **Datos:** Nombre obligatorio, color con valor inicial, descripción opcional y disponibilidad activa por defecto. El alta comparte los mismos controles con valores vacíos o iniciales.
- **Modificación retroactiva:** Editar conserva el identificador y actualiza la representación de las actividades vinculadas, sin confirmación reforzada.
- **Disponibilidad:** Desmarcar «Etiqueta activa» la inhabilita para nuevas asignaciones; marcar permite reutilizarla.
- **Validación y eliminación:** No permitir nombres duplicados. Eliminar se habilita solo si no hay actividades vinculadas (incluidas archivadas).

**Por validar:** Paleta de colores definitiva y presentación del aviso de eliminación no disponible.

### UI-15 — Catálogo de ubicaciones

![UI-15 — Catálogo de ubicaciones](peneles/UI-15.png)

**Tipo:** Pantalla independiente  
**Trazabilidad:** RF-08


- **Lugares frecuentes:** Buscar y listar ubicaciones activas, inactivas o todas. Tocar un lugar abre su formulario de edición.
- **Uso optativo:** No exige registrar en catálogo cada lugar. Se mantiene escritura libre en la actividad.
- **Preservar registros:** Desactivar conserva vínculos previos. Modificar el lugar se refleja retroactivamente; eliminar solo si no existen vínculos.

**Por validar:** Si se ofrecerá guardar un lugar libre como nuevo elemento del catálogo.

### UI-16 — Formulario de ubicación

![UI-16 — Formulario de ubicación](peneles/UI-16.png)

**Tipo:** Formulario reutilizable · alta y edición  
**Trazabilidad:** RF-08


- **Datos:** Nombre obligatorio, descripción opcional y estado activa por defecto. El identificador es automático.
- **Edición:** Cambiar el nombre no crea un lugar nuevo ni rompe sus asociaciones. Desactivar conserva registros históricos.
- **Validación y eliminación:** No permitir nombres duplicados. Eliminar se habilita solo si no hay actividades vinculadas, incluidas archivadas.
- **Alcance:** No se requiere geolocalización, dirección estructurada ni mapas externos.

**Por validar:** Presentación del aviso de nombre duplicado y referencia inactiva.

### UI-17 — Actividades archivadas

![UI-17 — Actividades archivadas](peneles/UI-17.png)

**Tipo:** Pantalla independiente  
**Trazabilidad:** RF-06, RF-12, RF-17


- **Consulta separada:** Las archivadas se omiten de las vistas de Agenda por defecto; son accesibles desde Ajustes y al incluirlas en la búsqueda.
- **Búsqueda:** Localizar por nombre y refinamiento mediante filtros reutilizables. El historial y los demás datos permanecen íntegros.
- **Restauración:** Al abrir una tarjeta se usa UI-06, sustituyendo Archivar por Restaurar. Se conserva el estatus y se retira solo la condición de archivo.
- **Eliminación:** Eliminar desde el detalle aplica la misma confirmación reforzada, sin atajos.

**Por validar:** Presentación de acciones del detalle archivado.

### UI-18 — Historial textual

![UI-18 — Historial textual](peneles/UI-18.png)

**Tipo:** Panel de consulta reutilizable  
**Trazabilidad:** RF-09, RF-10, RF-15


- **Reporte acumulativo:** Se muestra el texto generado por el sistema, con fecha y hora, cambios de valores y motivo opcional. El usuario no edita manualmente el reporte.
- **No hay versiones separadas:** No se reconstruyen versiones anteriores ni se ofrecen acciones de revertir; la única información anterior es la consignada en el texto.
- **Consulta:** Se propone mostrar el contenido completo con desplazamiento, conservando legibilidad incluso al crecer.
- **Búsqueda:** El motor de búsqueda puede consultar fragmentos de este reporte.

**Por validar:** Formato visual final y orden de lectura. RN-03 define los cambios que se incluyen.

### UI-19 — Filtros de consulta

![UI-19 — Filtros de consulta](peneles/UI-19.png)

**Tipo:** Panel reutilizable  
**Trazabilidad:** RF-02, RF-06, RF-12, RF-13, RF-16


- **Motor compartido:** Agenda abre una lista de actividades ordenadas por el mismo algoritmo de búsqueda. Se reutiliza UI-11 y se conserva el contexto de navegación.
- **Restricciones estrictas:** Mes, año y día de semana son opcionales y exactos; alcance de archivo: no archivadas, todas o solo archivadas.
- **Criterios ponderados:** Fecha y hora se comparan por cercanía; etiqueta, prioridad y estatus por coincidencia binaria. No se ofrecen rangos ni selección múltiple de una categoría.
- **Reutilización:** En Buscar se conservan los criterios anteriores y se comparten los valores. El acceso rápido retrasadas es una consulta estricta, sin restringir fechas.

**Por validar:** Distribución definitiva de criterios comunes y presentación de valores seleccionados.

### UI-20 — Cambio de estatus

![UI-20 — Cambio de estatus](peneles/UI-20.png)

**Tipo:** Selector emergente reutilizable  
**Trazabilidad:** RF-04, RF-09


- **Cuatro valores:** Pendiente, suspendida, completada y cancelada. No existe en progreso; retrasada se calcula y no se selecciona.
- **Confirmación:** Se permite elegir libremente cualquiera de los cuatro estatus. Aplicar conserva el registro y genera un reporte si cambia el estatus.
- **No equivale a eliminar:** Cancelar una actividad significa no realizarla, conservando datos, notas e historial.
- **Cancelar la ventana:** Cierra el selector sin modificar el valor.

**Por validar:** Presentación del motivo opcional de cambio de estatus.

### UI-21 — Motivo de modificación

![UI-21 — Motivo de modificación](peneles/UI-21.png)

**Tipo:** Ventana emergente reutilizable  
**Trazabilidad:** RF-03, RF-09, RF-10


- **Nota opcional:** Permite explicar la razón de una modificación sin hacer obligatorio documentar cada cambio. El botón permite guardar sin escribir motivo.
- **Agrupación:** El reporte de una operación incluye todos los campos efectivamente modificados y una nota de motivo común.
- **Confirmación de guardado:** Guardar sustituye valores vigentes y añade el reporte; volver a edición mantiene el formulario sin realizar cambios todavía.

**Por validar:** En qué operaciones mostrar esta ventana y si se desea permitir omitirla mediante una preferencia futura.

### UI-22 — Archivar o restaurar

![UI-22 — Archivar o restaurar](peneles/UI-22.png)

**Tipo:** Ventana emergente reutilizable  
**Trazabilidad:** RF-06


- **Archivar:** Retira la actividad de las vistas habituales, sin eliminarla ni alterar sus datos. Se conserva el estatus y se activa la marca archivada.
- **Restaurar:** La variante cambia título y acción a “Restaurar actividad”: informa que volverá a las vistas habituales, conservando sus datos.
- **Cancelar:** No altera el registro. No exige el texto de confirmación reforzada, porque es una operación reversible.

**Por validar:** Presentación de la variante de restauración; ambas operaciones se registran en historial.

### UI-23 — Descartar cambios

![UI-23 — Descartar cambios](peneles/UI-23.png)

**Tipo:** Ventana emergente reutilizable  
**Trazabilidad:** RF-01, RF-03, RF-05, RF-07, RF-08


- **Protección del formulario:** Se propone activar solo cuando el usuario intenta abandonar un formulario con cambios no guardados. No surge en consultas de solo lectura.
- **Seguir editando:** Acción principal; conserva todos los campos de la sesión de edición.
- **Descartar:** Pierde los cambios aún no guardados. El registro que ya existía permanece sin modificaciones y no se genera historial.

**Por validar:** Comportamiento ante retroceso del sistema, cierre de la app y posibles borradores locales.

### UI-24 — Eliminación reforzada

![UI-24 — Eliminación reforzada](peneles/UI-24.png)

**Tipo:** Ventana emergente reutilizable  
**Trazabilidad:** RF-17 · DAT-12


- **Advertencia explícita:** Identifica la acción irreversible y comunica que la actividad y el historial se eliminan de forma permanente.
- **Candado acordado:** Genera un texto aleatorio transitorio. La persona debe transcribirlo correctamente antes de poder activar Eliminar actividad.
- **Estado del ejemplo:** Texto incompleto: botón deshabilitado. Si el texto coincide, se habilita el botón destructivo y únicamente su activación confirma la eliminación.
- **Cancelar:** Cerrar o equivocarse no modifica los datos. No es autenticación ni requiere un servicio de CAPTCHA externo.

**Por validar:** Longitud y alfabeto del texto, consideración de mayúsculas y tratamiento de nuevos intentos.

### UI-25 — Advertencia de conflicto

![UI-25 — Advertencia de conflicto](peneles/UI-25.png)

**Tipo:** Ventana emergente reutilizable  
**Trazabilidad:** RF-18 · RN-06


- **Apertura:** Tras validar una creación, edición o duplicación, se abre si se detecta superposición entre actividades pendientes no archivadas, excluyendo la propia.
- **Información:** Identificar las actividades coincidentes con sus horarios. No inventar horarios ausentes; no avisar por intervalos que solo se tocan en el extremo.
- **Acciones:** Editar horario vuelve al formulario y conserva sus datos. Guardar de todos modos continúa con las reglas de guardado sin alterar otra actividad.
- **Sin bloqueo:** El conflicto es informativo y no impide la operación. Se reutiliza el diálogo para las distintas modalidades del formulario.

**Por validar:** Presentación de la lista cuando existen múltiples conflictos; deberá permitir desplazamiento.

### UI-26 — Exportar respaldo

![UI-26 — Exportar respaldo](peneles/UI-26.png)

**Tipo:** Pantalla independiente  
**Trazabilidad:** RF-19 · RNF-05


- **Contenido:** Genera una copia completa de las tres tablas, incluidas actividades archivadas, notas, historial, catálogo y relaciones. No modifica datos locales.
- **Destino:** Abre el selector de archivos del dispositivo. El usuario elige el nombre y la ubicación de destino, y confirma el archivo.
- **Privacidad:** Advertir que el archivo contiene información personal. No se requieren cuenta ni conexión cuando se guarda localmente.
- **Resultado:** Mostrar progreso si procede y después éxito con destino, o error comprensible. Cancelar no altera la base; una copia incompleta no debe presentarse como válida.

**Por validar:** Formato físico y protección del archivo por definir en arquitectura.

### UI-27 — Restaurar respaldo

![UI-27 — Restaurar respaldo](peneles/UI-27.png)

**Tipo:** Pantalla independiente  
**Trazabilidad:** RF-20 · RNF-06 · RNF-07


- **Selección y validación:** Elegir un archivo del dispositivo. Mostrar un resumen cuando sea válido; ante archivo incompleto, incompatible o incorrecto, avisar y no habilitar la restauración.
- **Sustitución aprobada:** Se reemplazan todas las actividades, catálogos y relaciones por los del respaldo. Si hay datos existentes, mostrar advertencia y solicitar confirmación explícita.
- **Candado propuesto:** Sobre una base no vacía, se propone transcribir texto aleatorio antes de habilitar Sustituir y restaurar. En base vacía, confirmación simple.
- **Resultado:** Solo informar éxito tras verificar integridad. Cancelar o fallar conserva la base previa; regresar a Ajustes y actualizar las vistas si se completa.

**Por validar:** Ratificar el texto reforzado de confirmación. En el ejemplo el texto incompleto mantiene deshabilitada la acción.

## 4. Navegación propuesta

- Agenda (UI-01 / UI-02) → seleccionar día → detalle (UI-06) o nueva actividad (UI-04).
- Agenda → Filtros (UI-19) → lista ordenada por similitud (UI-11, motor compartido) → detalle; el acceso rápido a retrasadas abre esa lista con restricción estricta sin limitar fechas.
- Buscar (UI-09 / UI-10) → resultados (UI-11) → detalle.
- Ajustes (UI-12) → etiquetas (UI-13 / UI-14), ubicaciones (UI-15 / UI-16), archivadas (UI-17), exportar respaldo (UI-26) o restaurar respaldo (UI-27).
- Detalle (UI-06) → editar (UI-07), duplicar (UI-08), historial (UI-18), estatus (UI-20), motivo (UI-21), archivar/restaurar (UI-22), eliminación (UI-24).
- Filtros (UI-19) se reutilizan según contexto; descartar cambios (UI-23) se reutiliza en formularios con modificaciones pendientes.
- Crear, editar o duplicar → validar → advertencia no bloqueante UI-25 si se detecta conflicto → guardar o volver a editar.

## 5. Validación pendiente

Validar las convenciones operativas propuestas en AG-FUN-01, los estados vacíos, el aspecto de los selectores y la accesibilidad. Las variantes (edición, alta, duplicación, restauración, etc.) reutilizan componentes, pero cada modo tiene reglas y efectos propios. Validar tamaños y comportamiento con teclado, desplazamiento y accesibilidad antes de seleccionar tecnología e implementar.

## 6. Control documental

| Versión | Fecha | Descripción |
|---|---|---|
| 0.2 | 19/12/2026 | Catálogo de 24 bocetos, trazabilidad funcional y supuestos por validar. |
| 0.3 | 19/12/2026 | Unificación de Agenda y Calendario; tres destinos de navegación, 23 bocetos y lista filtrada reutilizable. UI-03 queda absorbida por UI-01. |
| 0.4 | 19/12/2026 | Motor común de búsqueda y filtrado, catálogos consolidados y diálogo de conflicto UI-25 (24 bocetos). |
| 0.5 | 20/12/2026 | Ajustes incorpora respaldo manual; paneles UI-26 y UI-27 (26 bocetos). |
