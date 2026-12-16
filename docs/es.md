# Solutto Compliance Cycles para Moodle™

**Guía de instalación y uso · 1.0.0 · `local_slcycles`** · [English](en.md)

El equipo de formación necesita explicar por qué en junio dos personas cumplieron todos los requisitos y en diciembre solo una. Compliance Cycles conserva la lista de participantes y las ediciones de los cursos de cada período. Al cerrar, guarda las fechas de finalización disponibles en Moodle y el motivo por el que cada resultado se contabilizó o quedó excluido.

El informe permite revisar los registros de formación. No acredita la identidad, las competencias ni el cumplimiento normativo. El plugin no emite certificados, matricula participantes, reinicia cursos ni renueva automáticamente la formación.

## Instalar el plugin

Necesitas permisos de administración de Moodle y un alojamiento que permita instalar plugins locales. El mismo ZIP cubre dos series de Moodle LMS. La tabla recoge las versiones utilizadas en el laboratorio con Boost, PHP 8.3.35 e instalaciones separadas en MySQL 8.4.13 y PostgreSQL 17.12. Comprueba tu entorno antes de instalar. Las demás series de Moodle quedan fuera de la cobertura de esta versión.

| Serie y guía de Moodle | Versión de laboratorio | Ubicación del archivo instalado desde la raíz del código |
| --- | --- | --- |
| [Moodle 4.5 LTS](https://docs.moodle.org/405/en/Installing_plugins) | 4.5.17 | `local/slcycles/version.php` |
| [Moodle 5.3 LTS](https://docs.moodle.org/503/en/Installing_plugins) | 5.3.2 | `public/local/slcycles/version.php` |

1. Empieza en un sitio aislado. Revisa **Administración del sitio → Servidor → Entorno** y comprueba que el cron funciona. Haz una [copia completa del sitio](https://docs.moodle.org/503/en/Site_backup) con el código, la configuración, la base de datos y `moodledata` del mismo instante. Verifica que puedes restaurarla.
2. Coteja el archivo descargado con el manifiesto y la huella SHA-256 de la versión cuando estén disponibles. El instalador contiene `slcycles/version.php`, código fuente, licencia y guías en `slcycles/docs/`. Instala solo ese ZIP. Puedes usarlo sin bloques adicionales, Learning Plans, Time Tracking, claves de activación ni servicios externos.
3. En **Administración del sitio → Plugins → Instalar plugins**, sube el ZIP y revisa el componente, la versión y el resultado de la validación. Detente si la ruta es incorrecta o falla la validación. Si la instalación web está deshabilitada, pide al responsable del alojamiento que coloque `slcycles` en la ruta de la tabla. Evita anidar dos carpetas `slcycles`.
4. Completa **Administración del sitio → Notificaciones**. Busca `local_slcycles` en la vista general de plugins. En administración, busca **Solutto Compliance Cycles** y selecciona **Abrir Compliance Cycles**. La ruta directa para ambas series es `/local/slcycles/index.php`, relativa a la URL de tu Moodle.
5. Revisa **Conservación en meses** antes de cargar registros. Confirma la zona horaria del sitio y la tarea programada **Eliminar los ciclos de formación cuyo plazo de conservación haya vencido**. Lee [Conservación y privacidad](#conservación-y-privacidad) antes de reducir el plazo.

## Preparar Moodle y delegar accesos

Activa el seguimiento de finalización en **Administración del sitio → Características avanzadas** y en los ajustes de cada curso. En **Más → Finalización del curso**, configura al menos un [criterio de finalización](https://docs.moodle.org/503/en/Course_completion_settings). Comprueba la fecha de finalización de un participante después de ejecutar el cron. Una nota, una matrícula o la marca de una actividad por sí solas no acreditan la finalización del curso.

Crea una cohorte con al menos un participante. Matricula a las personas en las ediciones correctas desde Moodle. Para repetir un curso, prepara una edición con un ID de Moodle distinto. Si reasignas el mismo curso, puede conservarse la fecha de finalización anterior.

**El acceso del personal se configura en dos pasos.** Desde **Administración del sitio → Usuarios → Permisos**, define un rol asignable a nivel de sistema y asígnalo a la cuenta del equipo. Concede solo las capacidades necesarias de la tabla. Después, como administrador del sitio, abre **Acceso por cohorte**, elige un **Miembro del equipo** con cuenta activa y confirmada, selecciona la **Cohorte** y pulsa **Asignar cohorte**. Los administradores del sitio ya tienen acceso a todas las cohortes.

| Tarea | Capacidades mínimas de sistema | Condición adicional |
| --- | --- | --- |
| Ver requisitos propios | `local/slcycles:my` | Se concede por defecto a usuarios autenticados. Requiere estar en la lista confirmada. |
| Consultar y comparar informes | `local/slcycles:view` | Cohorte asignada |
| Preparar y confirmar un ciclo | `local/slcycles:view` y `local/slcycles:manage` | Cohorte asignada |
| Cerrar un ciclo | `local/slcycles:view` y `local/slcycles:close` | Cohorte asignada |
| Descargar un informe cerrado | `local/slcycles:view` y `local/slcycles:export` | Cohorte asignada |

En Boost, abre **Solutto Compliance Cycles** en el menú principal. Comprueba los permisos con una cuenta distinta de la de administración. Un revisor de Dock A debe poder consultar esa cohorte y recibir una denegación en el informe y el CSV de Dock B. La docencia de un curso no otorga acceso colectivo por defecto. Para revocar la delegación, elige **Retirar acceso** en la fila de la persona y cohorte, y vuelve a probar el enlace al informe. Si el acceso persiste, revisa los demás roles asignados.

## Preparar un ciclo

1. Pulsa **Nuevo ciclo**. Escribe un **Código del plan** como `SAFETY`, un **Nombre del plan** como *Safety Review* y la **Versión** `1`. Elige Dock A, el año y el período. Puedes elegir enero a junio, julio a diciembre o el año natural completo. El período debe ser actual o futuro y no puede solaparse con otro del mismo plan y cohorte.
2. Vincula cada **Código de requisito** con una **Edición del curso**. Por ejemplo, vincula `SB` con Site Basics (`SB-1`) e `IR` con Incident Reporting (`IR-1`). Usa cada código y cada curso una sola vez. Los códigos admiten entre 1 y 50 caracteres y empiezan por letra o número. Usa A–Z, dígitos, puntos, guiones y guiones bajos. Añade filas si necesitas más.
3. Pulsa **Revisar lista**. Comprueba las fechas, la zona horaria del sitio, la versión, los participantes y las ediciones. Contrasta cualquier cambio de curso con la versión anterior. Revisa los avisos de matrículas faltantes y cuentas suspendidas. Pulsa **Modificar selección** para corregir un curso o ajusta la cohorte en Moodle y vuelve a revisar.
4. Elige **Confirmar ciclo** cuando la lista sea correcta. La confirmación fija la lista de participantes y los cursos obligatorios. Los cambios posteriores en la cohorte no actualizan esa lista. Si algo cambia durante la revisión, comprueba la nueva vista previa antes de confirmar.
5. Para preparar el período siguiente, abre **Informes por cohorte → Ver ciclo → Usar como punto de partida**. Conserva el código del plan, selecciona el nuevo período y escribe la nueva versión. Mantén los códigos de los requisitos equivalentes y cambia los ID de los cursos. Añade por separado los requisitos nuevos.

## Consultar tu progreso

Abre **Mis requisitos → Consultar requisitos**. Tu total cuenta cursos. El informe de la cohorte cuenta personas que han cumplido todos los requisitos. Consulta **Detalle por curso** y compara las fechas con el período. Si cumples todos los requisitos, la fecha de la última finalización válida indica cuándo completaste el conjunto. En un ciclo abierto usa el enlace al curso si aparece. Si no tienes acceso, pide al responsable de formación que revise tu matrícula y la edición del curso.

Una finalización cuenta desde la medianoche del primer día hasta justo antes de la medianoche siguiente al último día, en la zona horaria guardada. Una fecha del mismo período puede contar aunque se haya confirmado la lista más tarde. **Anterior al inicio** indica que la fecha registrada precede al ciclo. Consulta qué edición debes cursar antes de repetir actividades.

## Revisar, cerrar y comparar

Abre **Informes por cohorte → Ver ciclo**. Cuando el estado sea **Pendiente de cierre**, contrasta la lista, las fechas y los motivos con Moodle. Conserva los cursos de origen hasta terminar la revisión.

| Estado | Acción |
| --- | --- |
| Sin finalización registrada | Comprueba el informe de finalización del curso. Con una fuente disponible y sin registro, el requisito sigue pendiente. |
| Recálculo pendiente | Deja terminar el cron y vuelve a abrir el informe. La fecha registrada determina el período. |
| Fuente no disponible | Revisa el curso, el seguimiento y los criterios. Recupera el acceso a la fuente original antes de cerrar. |
| Revisar fecha futura o Posterior al plazo | Comprueba el reloj, la zona horaria y la fecha registrada. Esa finalización queda excluida. |

Pulsa **Revisar y cerrar**, revisa los totales y selecciona **Confirmar cierre**. Comprueba **Cierre registrado el** y la fecha prevista de eliminación. Ante una interrupción, vuelve a abrir el informe antes de reintentar. El ciclo cerrado conserva lo observado en ese momento. No permite reconstruir datos ya sustituidos en Moodle. Documenta aparte las correcciones posteriores con el ID del ciclo y la fecha.

Cuando existan dos períodos cerrados del mismo plan y cohorte, pulsa **Comparar períodos cerrados** y selecciona **Comparar con**. Revisa el total de participantes de cada período, las ediciones que cambiaron, los requisitos nuevos o retirados y los cambios de lista. Una baja de la lista indica un cambio de población.

**Descargar CSV** exporta un solo período cerrado. Importa el archivo como UTF-8 con separador de coma y lee los códigos como texto. Hay una fila de detalle por persona y requisito conservados. Verifica `cycle_id`, `revision`, `timezone`, `start_inclusive`, `end_exclusive` y `closed_at`. Para cada `participant_code`, cuenta las filas cuyo campo `reason` sea `in_window`. Si `completed_at` está vacío, no constaba una fecha de finalización. El archivo excluye nombres de participantes, correos, notas y tiempo activo. Guárdalo en un lugar autorizado.

### Ejemplo con datos ficticios

North Quay utiliza la zona America/Bogota. En la versión 2, dos ediciones nuevas sustituyen a `SB-1` e `IR-1`, y Equipment Check (`EC`) pasa a ser obligatorio.

| Dock A, 2026 | Participante | Site Basics | Incident Reporting | Equipment Check | Resultado |
| --- | --- | --- | --- | --- | --- |
| Ene–jun · v1 | Alex · NQ01 | 4 feb | 30 jun 23:59:59 | No exigido | 2/2 |
| Ene–jun · v1 | Jamie · NQ02 | 10 feb | 3 mar | No exigido | 2/2 |
| Jul–dic · v2 | Alex · NQ01 | 1 jul 00:00 | 12 ago | 15 jun | 2/3 |
| Jul–dic · v2 | Jamie · NQ02 | 2 jul | 10 sep | 18 nov | 3/3 |

El informe de junio muestra **2 de 2 personas** y cuatro filas de CSV. El de diciembre muestra **1 de 2 personas** y seis filas. El segundo informe indica `before_window` para la finalización de Alex del 15 de junio. Abre otra vez junio para comprobar el resultado anterior. Para ensayar hoy, elige un período actual y cuentas de prueba. No puedes crear un ciclo que ya haya terminado.

## Conservación y privacidad

El tamaño de la lista confirmada se mantiene. Si se elimina un registro individual antes del cierre, el resumen cuenta los cumplimientos comprobables sobre la lista original. El resultado eliminado es desconocido. Interpreta como incompletos el informe y cualquier CSV con menos filas. Tras el cierre, borrar el detalle conserva los totales guardados. Si faltan datos de la lista anterior, la vista previa omite los cambios de participantes. Si se elimina la cohorte, solo los administradores del sitio pueden abrir el informe histórico. Las herramientas de privacidad de Moodle siguen disponibles.

El valor predeterminado es **24 meses naturales** desde el final del período. El ajuste del sitio admite entre 1 y 999 meses y afecta también a los ciclos existentes. Si el período termina el 30 de junio de 2026, el plazo predeterminado vence el 1 de julio de 2028 a medianoche en la zona guardada. La tarea diaria elimina definitivamente los ciclos vencidos, incluso los que siguen sin cerrar, junto con sus listas, requisitos y observaciones. Conserva los cursos, matrículas y finalizaciones de Moodle y las delegaciones de acceso del personal.

El plugin guarda ID de usuario, códigos de referencia, acciones del personal, datos de cohortes y cursos, fechas de finalización y motivos. Las vistas autorizadas consultan los nombres en Moodle. Un código puede identificar a una persona. Utiliza números de identificación adecuados y evita datos personales en los títulos. Gestiona las exportaciones y eliminaciones individuales desde las herramientas de privacidad de Moodle. Al eliminar los detalles personales y los vínculos del personal, los totales de los cierres pueden superar el detalle disponible. Aplica la política de conservación de tu organización también a las descargas y copias de seguridad.

## Actualizar, recuperar o desinstalar

- **Actualización.** Esta es la primera versión. No existe una versión anterior de producción desde la que actualizar. Para una actualización futura, consulta las versiones de origen admitidas y las instrucciones de destino. Ensaya en una copia aislada. Haz una copia completa del sitio, pausa las escrituras, sustituye el componente y completa **Notificaciones**. Antes de reabrir el acceso, comprueba la versión, los permisos y cohortes, un cierre, una lista abierta, el CSV, el cron y la conservación.
- **Recuperación.** Ante un fallo de instalación o actualización, detén las escrituras y anota la hora y el error. [Restaura el sitio](https://docs.moodle.org/503/en/Site_restore) en aislamiento con el código, la configuración, la base de datos y `moodledata` del mismo instante. Desactiva el correo saliente y las integraciones externas en la copia. Revisa los totales, los permisos y las solicitudes de eliminación posteriores a la copia antes de volver al servicio. Una copia de curso o un CSV no restauran los ciclos de todo el sitio.
- **Desinstalación.** La desinstalación elimina las tablas, el historial y los accesos asignados por el plugin. Verifica una copia recuperable y solicita la autorización correspondiente. En la vista general de plugins, desinstala `local_slcycles` y retira su código siguiendo las indicaciones. Nunca desinstales como parte de una actualización.

## Soporte y licencia

La cobertura anual para un sitio de producción incluye las actualizaciones publicadas para la serie cubierta durante el período pagado, guías de autoservicio y comunicación de fallos. La instalación, migración y personalización se cotizan aparte. No se garantiza un tiempo de respuesta. La copia instalada mantiene su licencia GNU GPL v3 o posterior cuando termina la cobertura.

Comunica un fallo reproducible mediante el registro de incidencias enlazado desde la ficha del producto o por correo a [Solutto Consulting](mailto:info@soluttoconsulting.com). Incluye las versiones de Moodle, PHP, base de datos y plugin, el rol, los pasos, el resultado esperado y el error depurado. Para casos sensibles utiliza el correo privado. Omite contraseñas, datos reales de participantes y archivos sin depurar.

Moodle™ es una marca de Moodle Pty Ltd. Desarrollo, documentación y revisión de Solutto Consulting LLC y Gilson Rincón <gilson.rincon@soluttoconsulting.com>. GNU GPL v3 o posterior.
